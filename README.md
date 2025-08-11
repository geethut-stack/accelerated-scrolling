# accelerated-scrolling
ahk script that helps speed up the mouse scroll wheel scrolling

#Requires AutoHotkey v2.0
#SingleInstance
#NoTrayIcon
A_MaxHotkeysPerInterval := 120
ProcessSetPriority("High")
SetDefaultMouseSpeed 0

; Configurable settings
timeout := 500   ; Time window for scroll acceleration (ms)
boost := 30      ; Distance threshold for acceleration
limit := 60      ; Max scroll speed

; Runtime variables
distance := 0
vmax := 1

; Hotkeys
WheelUp:: Scroll("WheelUp")
WheelDown:: Scroll("WheelDown")


Scroll(hotkey) {
    global
    static t := 0
    if (A_PriorHotkey = hotkey && A_TimeSincePriorHotkey < timeout) {
        distance++
        t := A_TimeSincePriorHotkey
        v := (t < 80 && t > 1) ? (250.0 / t) - 1 : 1
        if (boost > 1 && distance > boost) {
            if (v > vmax)
                vmax := v
            else
                v := vmax
            v *= distance / boost
        }
        v := (v > 1) ? ((v > limit) ? limit : Floor(v)) : 1
        MouseClick(hotkey, , , v)
    } else {
        distance := 0
        vmax := 1
        MouseClick(hotkey)
    }
}
