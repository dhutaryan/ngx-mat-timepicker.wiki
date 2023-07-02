## MatTimepicker


| Name | Default | Description |
| - | - | - |
| @Input()<br>color: ThemePalette | `primary` | Color palette to use on the timepicker |
| @Input()<br>disabled: boolean | - | Whether the timepicker pop-up should be disabled |
| @Input()<br>opened: boolean | `false` | Whether the timepicker is open |
| @Input()<br>openAs: TimepickerOpenAs | `popup` | Whether the timepicker mode which determines what the timepicker will be opened as |
| @Input()<br>mode: 'dial' \| 'dialog' | `dial` | Timepicker display mode |
| @Input()<br>format: '12h' \| '24h' | `12h` | Timepicker period format |
| @Input()<br>showToggleModeButton: boolean | `true` | Show or hide toggle button between dial and input |
| @Input()<br>minuteInterval: number | `1` | Step for minutes |
| @Input()<br>xPosition: TimepickerDropdownPositionX | `start` | Preferred position of the timepicker in the X axis |
| @Input()<br>yPosition: TimepickerDropdownPositionY | `below` | Preferred position of the timepicker in the Y axis |
| @Output('closed')<br>closedStream: EventEmitter<void> | - | Emits when the timepicker has been closed |
| timepickerInput: C | - | The input element this timepicker is associated with |
| id: string | - | The id for the timepicker |


## MatTimepickerInput