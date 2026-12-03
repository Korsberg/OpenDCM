# Architecture

Planned layout of `OpenDCM/` (SwiftUI, MVVM):

| Folder | Content |
|---|---|
| `App/` | App entry point and navigation |
| `Core/HA/` | REST and WebSocket client, entity models |
| `Core/Store/` | Settings and keychain |
| `Features/Flow/` | Flow diagram |
| `Features/History/` | Swift Charts views |
| `Features/Menus/` | Pump menu views |
| `Features/Alarms/` | Alarm views |
| `Resources/` | Own graphics, localisation |
| `Config/` | Example configuration |

Writing is limited to one path: the "Change" screens call Home Assistant services on the gateway's write entities (number, switch, select, button), and only after a Face ID unlock that turns on the gateway's write switch. The gateway sends the value to the pump, confirms it by reading it back, and then turns the write switch off again. Every other view is read-only.
