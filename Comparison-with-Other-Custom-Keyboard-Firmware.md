## FAK

https://github.com/semickolon/fak

FAK is a keyboard firmware for the low-cost CH55x series of MCUs.

It uses Nickel for its keymap definitions.

Feature Comparison (per https://github.com/semickolon/fak/blob/a92846f06d0f82b35958f7a0871ee83384d405da/README.md#features)

| Key | Feature | Smart Keymap Support| Remark
| --- | --- | :-: | --- |
| Composable Key Codes | `key & modifier key` | Implemented | 'Keyboard key & modifier' uses similar syntax. |
|                     | `tap & hold key` | Implemented | Tap-Hold keys use similar syntax. |
| | `modifier key & layer modifier` | Not Implemented | |
| Partial and Full Transparency | Full layer transparency | Implemented | |
|  | Partial layer transparency | Not Implemented | |
| Layers | `MO` | Implemented | |
|  | `TG` | Not Implemented | |
|  | `DF` | Implemented | |
|  | `TO` | Not Implemented | |
| Complex Tap Hold Behaviors | per key configuration | Not Implemented | |
| | granular resolution configuration | Not Implemented | |
| | quick tap | Not Implemented | |
| | quick tap interrupt | Not Implemented | |
| | global quick tap | Not Implemented | |
| | global quick tap (ignore consecutive) | Not Implemented | |
| | eager decision | Not Implemented | |
| Tap Dance | | Not Implemented | |
| Combos | | Implemented | Named "chords" in smart-keymap. |
| Sticky mods | | Implemented |  |
| Sticky layers | | Not Implemented |  |
| Mouse keys | | Not Implemented |  |
| Caps Word | | Implemented |  |
| Macros | | Not Implemented |  |
| Conditional Layers | | Not Implemented |  |
| Repeat Key | | Not Implemented |  |
| Transparent Layer Exit | | Not Implemented |  |

