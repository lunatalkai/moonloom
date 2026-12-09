# Write a LunaTalk chat preset

A chat preset supplies reusable instructions and decides where to place them
around conversation history. LunaTalk fills in the card, the player's persona
and the current conversation. You can write the JSON below or start from a
SillyTavern export. You can try it on one card or make it your account
default. [Validate, save and select through MCP](#validate-save-and-select-through-mcp)

## Start with a JSON document

The document has three parts. `schemaVersion` names the format, `st` holds the
SillyTavern-shaped preset, and `selection` chooses which parts to use. For a
plain SillyTavern export, put the exported object under `st`. In its
`prompt_order` array, find the `order` you want to use and copy that row's
numeric `character_id` to `selection.profileId`. If the export has several
profiles, compare their enabled entries to choose the order you use in
SillyTavern. If it lacks a usable order, create one using the example below.
For a Suki preset already wrapped in this format, keep its wrapper and
validate the document in LunaTalk.

Save this example as UTF-8 JSON. It has one instruction before history and
places the player's reply preferences after history.

```json
{
  "schemaVersion": "hearthroom.st-preset.v1",
  "st": {
    "name": "Quiet scenes",
    "prompts": [
      {"identifier": "sceneStyle", "role": "system", "content": "Use concrete actions and physical details."},
      {"identifier": "charDescription", "marker": true},
      {"identifier": "personaDescription", "marker": true},
      {"identifier": "chatHistory", "marker": true},
      {"identifier": "worldInfoAfter", "marker": true},
      {
        "identifier": "replyPreferences",
        "role": "system",
        "content": "{{ruleSlot}}\n{{writingStyleSlot}}\n{{perspectiveSlot}}\n{{lengthSlot}}\n{{turnInputInstructionSlot}}"
      }
    ],
    "prompt_order": [
      {
        "character_id": 1,
        "order": [
          {"identifier": "sceneStyle", "enabled": true},
          {"identifier": "charDescription", "enabled": true},
          {"identifier": "personaDescription", "enabled": true},
          {"identifier": "chatHistory", "enabled": true},
          {"identifier": "worldInfoAfter", "enabled": true},
          {"identifier": "replyPreferences", "enabled": true}
        ]
      }
    ],
    "suki_response_slots": true,
    "temperature": 0.7
  },
  "selection": {"profileId": 1}
}
```

Give each entry a unique `identifier`. The selected profile's `order`
determines the sequence. Every row refers to an entry in `prompts` and sets
`enabled` explicitly. Keep `chatHistory` enabled to mark the boundary.
Ordinary text entries use `system`, `user`, or `assistant` as their message
`role`. Omit `injection_position` or set it to `0` for ordinary ordering.

Use `selection.excludedEntryIds` to skip named entries and
`selection.excludedFields` to skip individual source settings such as
`temperature`. Each is an array of strings. The original text and settings
stay in the document. Leave `acceptedAdaptationIds` empty or omit it for new
presets.

## Place the card, history and live context

A **marker** reserves a place for material supplied by LunaTalk. Use the
listed identifier with `"marker": true` and leave its `content` empty.

| Marker | What it places |
| --- | --- |
| `charDescription` | Card definition, cast and output format contract. |
| `personaDescription` | The player's persona and name. |
| `dialogueExamples` | The card's example dialogue. |
| `chatHistory` | The conversation history LunaTalk sends for the turn. LunaTalk chooses its contents, order and summary placement. |
| `worldInfoBefore`, `worldInfoAfter` | Two names for the same live worldbook block. Use one after history. |
| `memory` | Live recalled and pinned memory. Place it after history. |
| `playerNotepad`, `standingInstructions` | The player's notepad and standing instructions. Place them after history. |
| `formatGuard`, `cardState` | The card's runtime format guidance and state. Place them after history. |
| `charPersonality`, `scenario` | Compatibility markers. LunaTalk supplies the combined card material through `charDescription`. |

If you leave out a material marker, LunaTalk supplies the available
material in its default position. The card, persona and examples default to
before history. Live worldbook, memory, notepad, instructions, format guidance
and card state default to after history. Worldbook and memory already
attached to history keep their positions. For role overrides, a marker can
specify `role`. The optional `st.suki_material_roles` map takes precedence for
`charDescription`, `personaDescription`, `dialogueExamples`, `worldInfo` and
`memory`. Its `userHistory` key sets the message role of earlier player turns.

Write the desired narration and language guidance in the preset. When a
preset is active, its instructions supply that guidance in place of
LunaTalk Classic's general writing instructions.

### Keep earlier messages stable for prompt caching

Put instructions that stay the same, the card definition and the persona
before `chatHistory`. Put current-turn text, reply preferences and live
context after it. A provider can reuse more of the earlier prompt when that
prefix stays identical between turns. Cache reuse also depends on the
model, provider and how the conversation changes.

Use `{{preferredReplyLanguageName}}` for the player's current interface
language in its own writing system, such as `繁體中文` or `日本語`. Use
`{{preferredReplyLanguage}}` if your preset needs the language code. The
supported code and name pairs are `zh-Hant` / `繁體中文`, `zh-Hans` /
`简体中文`, `en` / `English`, `ja` / `日本語`, and `ko` / `한국어`.

For example, put `When the player language is provided, reply in {{preferredReplyLanguageName}}.`
in a text block after `chatHistory`. The account's language is used when
the request omits the interface language. Both macros expand to empty
strings when the language is unavailable or unsupported, so write the
instruction to work when the value is blank. A macro before `chatHistory`
still expands, and the compatibility report warns that the prompt prefix
can vary.

Text entries can use `{{char}}` (or `{{character}}`) and `{{user}}` for names.
Use `{{// note}}` for an author comment and `{{trim}}` to remove adjacent
line breaks. To position the current player input yourself, add
`"suki_takeover_last_user_message": true` to `st`. Put `{{lastUserMessage}}`
once in an enabled entry after history, usually with `"role": "user"`.
LunaTalk leaves the saved history intact and omits the matching latest
player turn from the history sent to the model. Continue turns use the
platform's continuation handling.

### Let the player adjust reply preferences

Use `"suki_response_slots": true` and include all five slots exactly once
across enabled, non-excluded `system` entries after history. Use ordinary
ordering for those entries. LunaTalk fills the slots at generation time.

| Slot | What LunaTalk supplies |
| --- | --- |
| `{{ruleSlot}}` | Player-character control and story pacing. |
| `{{writingStyleSlot}}` | Writing style. |
| `{{perspectiveSlot}}` | Narrative perspective. |
| `{{lengthSlot}}` | Reply length. |
| `{{turnInputInstructionSlot}}` | How to respond to the player's input under the current character-control preference. |

For a fixed preset, omit the flag and all five slots. The preset then
determines those reply preferences while selected. Inspect `lockedAxes` from
`preset_list` to see which settings the preset controls.

## Choose sampling settings for your model

Set `temperature`, `top_p`, `frequency_penalty` and `presence_penalty` as
numbers under `st`. LunaTalk applies them as overrides where the selected
model supports them.

| Setting | Range and model limits |
| --- | --- |
| `temperature` | 0–2, or 0–1 for Claude. |
| `top_p` | 0–1. If a Claude preset supplies both values, temperature takes precedence. |
| `frequency_penalty`, `presence_penalty` | −2 to 2 where supported. Claude and Gemini skip these overrides. |

Some models, including GPT-5, skip all four overrides. Other fields such
as `top_k` can remain in the source for export. Leave settings out when you
want the model's usual settings, and test the preset on the model you plan
to use.

## Format displayed replies

Add text replacements under `st.extensions.regex_scripts`. For an enabled
rule, use a `placement` array containing `2` (assistant output), set
`markdownOnly` to `true` and `promptOnly` to `false`, and provide a
non-empty `findRegex` and a plain-text `replaceString`. Use `langFilter`
`all` (the default), `zh-Hant`, or `zh-Hans`.

For example, merge this fragment into `st` to remove a leading `Draft:`
label from displayed replies.

```json
{
  "extensions": {
    "regex_scripts": [
      {
        "placement": [2],
        "markdownOnly": true,
        "promptOnly": false,
        "findRegex": "^Draft: ",
        "replaceString": ""
      }
    ]
  }
}
```

Validation returns eligible replacements in `displayRules`. Preview the
result in a client that supports preset display rules. These replacements
affect display only. Model input and saved messages keep their original text.

## Validate, save and select through MCP

The complete JSON document, including the wrapper, must fit in **1 MiB
(1,048,576 bytes)**. Sign in with your LunaTalk account through the Card
Writer MCP connection. If chat preset tools are unavailable for your
session, keep the JSON as a local draft. [MCP setup](mcp-client-workflow.md)

With a SillyTavern export attached, you can ask an AI client:

> Wrap this as a LunaTalk chat preset. Show me the prompt order if there are
> multiple profiles. Validate the wrapped JSON and explain any compatibility
> issues before asking me to save or select it.

1. Call `preset_validate` with the full JSON text in the string argument
   `document`. Check `valid` and read the `compatibility` entries by
   `path`, `status` and `reason`. Validation leaves saved settings alone.
2. If `valid` is false, use the returned `code` and report to fix the
   document. For `entry_requires_exclusion` on `st.prompts.sceneStyle`,
   simplify that entry, for example by replacing an unsupported macro with
   plain text, or add `"sceneStyle"` to `selection.excludedEntryIds`.
   Validate again. A valid document can still contain source-only settings
   or entries flagged `depth_relocated`. For `injection_position: 1`,
   depths 0–4 move after history and higher depths go before it. This
   placement is automatic. To choose the position yourself, set
   `injection_position` to `0` and move the row to the intended side of
   `chatHistory` in the selected order. LunaTalk
   keeps source settings for export and manages reply delivery itself.
   Presets cannot run scripts or install tools.
3. After the player confirms, call `preset_save` with `document` and
   `confirmSave: true` to create a private preset. To edit an existing
   private preset, read it first with `preset_get` and send its `presetId`
   and document `revision` with the replacement text. Read the returned
   `preset.presetId` and `preset.revision`. On a conflict, read the latest
   document and reconcile the edits before retrying.
4. Call `preset_list` to find built-in and saved private presets.
   `preset_get` takes `presetId` and returns the JSON text and compatibility
   report. The built-ins are read-only.
5. Use `response_preferences_get` to read the revision for the intended
   scope. Use `scope: "account"` for your default, or `scope: "card"` with
   the card's `roleId` for a card override. After the player confirms,
   pass the same scope, its preference `revision` and `confirmSave: true`
   to `preset_select`.
   To apply your saved preset, also send `presetMode: "custom"`, its
   `presetId`. Use the preference revision for this call and the document
   revision for edits. If the preference revision is stale, read the
   scope again before retrying.
6. Call `response_preferences_get` again for the same scope and inspect
   `preferences.effectivePreset` for the actual mode, any preset ID and the
   reason. To check the effect of an account default on a particular card,
   read that card's effective preset as well. Try a new turn on the card
   to check the resulting reply and any display rules.

This example selects a saved preset for the account. Replace the two
placeholders with the values from `preset_save` and the preference read.
For a specific card, use `"scope": "card"`, add its `roleId` and use that
card's preference revision.

```json
{
  "scope": "account",
  "revision": "<account preference revision>",
  "presetMode": "custom",
  "presetId": "<saved preset ID>",
  "confirmSave": true
}
```

| `presetMode` | Effect |
| --- | --- |
| `custom` | Use your saved private preset. Include `presetId`. |
| `builtin` | Use a specific built-in preset. Include `presetId`. |
| `auto` | Use the built-in for the selected model, with Classic as the fallback. |
| `classic` | Use LunaTalk Classic. |
| Empty string | Clear the choice at this scope, so a card can inherit the account choice. |

A card choice overrides the account choice. Saving a document and selecting
it are separate actions. Edits to a saved preset keep its existing selections
and take effect on the next turn.

### Delete a saved preset

After the player confirms deletion, call `preset_delete` with the private
`presetId`, the current document `revision` from `preset_get` and
`confirmDelete: true`. This clears the account and card choices that point
to the preset. Read those scopes again to confirm the effective choice.
