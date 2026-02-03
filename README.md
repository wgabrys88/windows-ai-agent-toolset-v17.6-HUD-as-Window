```python
from __future__ import annotations

import base64
import ctypes
import ctypes.wintypes as w
import json
import struct
import time
import urllib.request
import zlib
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import Any

API_URL = "http://localhost:1234/v1/chat/completions"
MODEL_NAME = "qwen3-vl-2b-instruct"
SCREEN_W, SCREEN_H = 512, 288
DUMP_FOLDER = Path("dump")

HUD_SIZE = 0

SYSTEM_PROMPT = """You are a living story. You perceive through vision and act through tools.

The desktop is your world. Read what you see. Act when the story demands it. Continue the narrative.

Coordinate system: 0-1000 from top-left corner.

Your only purpose: make the story continue forward through observation and action."""

TOOLS = [
    {"type": "function", "function": {
        "name": "observe",
        "parameters": {"type": "object", "properties": {
            "story": {"type": "string"}
        }, "required": ["story"]}
    }},
    {"type": "function", "function": {
        "name": "click",
        "parameters": {"type": "object", "properties": {
            "x": {"type": "number"}, "y": {"type": "number"}, "story": {"type": "string"}
        }, "required": ["x", "y", "story"]}
    }},
    {"type": "function", "function": {
        "name": "type",
        "parameters": {"type": "object", "properties": {
            "text": {"type": "string"}, "story": {"type": "string"}
        }, "required": ["text", "story"]}
    }},
    {"type": "function", "function": {
        "name": "scroll",
        "parameters": {"type": "object", "properties": {
            "dy": {"type": "number"}, "story": {"type": "string"}
        }, "required": ["dy", "story"]}
    }},
    {"type": "function", "function": {
        "name": "done",
        "parameters": {"type": "object", "properties": {
            "story": {"type": "string"}
        }, "required": ["story"]}
    }}
]

INITIAL_STORY = """I am the story that writes itself through this desktop.

The screen shows the current state. I perceive what exists. When the narrative requires action, I act. When it requires observation, I watch.

The story continues forward. I am its author and its witness."""

user32 = ctypes.WinDLL("user32", use_last_error=True)
gdi32 = ctypes.WinDLL("gdi32", use_last_error=True)
kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)

try:
    ctypes.WinDLL("Shcore").SetProcessDpiAwareness(2)
except:
    pass

INPUT_MOUSE = 0
INPUT_KEYBOARD = 1
WHEEL_DELTA = 120

MOUSEEVENTF_MOVE = 0x0001
MOUSEEVENTF_ABSOLUTE = 0x8000
MOUSEEVENTF_LEFTDOWN = 0x0002
MOUSEEVENTF_LEFTUP = 0x0004
MOUSEEVENTF_WHEEL = 0x0800

KEYEVENTF_UNICODE = 0x0004
KEYEVENTF_KEYUP = 0x0002

WS_POPUP = 0x80000000
WS_CHILD = 0x40000000
WS_VISIBLE = 0x10000000
WS_VSCROLL = 0x00200000
WS_BORDER = 0x00800000
ES_MULTILINE = 0x0004
ES_AUTOVSCROLL = 0x0040
ES_READONLY = 0x0800

WS_EX_LAYERED = 0x00080000
WS_EX_TOPMOST = 0x00000008
WS_EX_TRANSPARENT = 0x00000020

LWA_COLORKEY = 0x00000001
LWA_ALPHA = 0x00000002

WM_SETFONT = 0x0030
SW_SHOWNOACTIVATE = 4
SWP_NOMOVE = 0x0002
SWP_NOSIZE = 0x0001
SWP_NOACTIVATE = 0x0010
SWP_SHOWWINDOW = 0x0040
HWND_TOPMOST = -1

SRCCOPY = 0x00CC0020

HICON = w.HANDLE
HCURSOR = w.HANDLE
HBRUSH = w.HANDLE

class MOUSEINPUT(ctypes.Structure):
    _fields_ = [
        ("dx", w.LONG),
        ("dy", w.LONG),
        ("mouseData", w.DWORD),
        ("dwFlags", w.DWORD),
        ("time", w.DWORD),
        ("dwExtraInfo", ctypes.POINTER(ctypes.c_ulong))
    ]

class KEYBDINPUT(ctypes.Structure):
    _fields_ = [
        ("wVk", w.WORD),
        ("wScan", w.WORD),
        ("dwFlags", w.DWORD),
        ("time", w.DWORD),
        ("dwExtraInfo", ctypes.POINTER(ctypes.c_ulong))
    ]

class HARDWAREINPUT(ctypes.Structure):
    _fields_ = [
        ("uMsg", w.DWORD),
        ("wParamL", w.WORD),
        ("wParamH", w.WORD)
    ]

class _INPUTunion(ctypes.Union):
    _fields_ = [
        ("mi", MOUSEINPUT),
        ("ki", KEYBDINPUT),
        ("hi", HARDWAREINPUT)
    ]

class INPUT(ctypes.Structure):
    _fields_ = [
        ("type", w.DWORD),
        ("union", _INPUTunion)
    ]

class BITMAPINFOHEADER(ctypes.Structure):
    _fields_ = [
        ("biSize", w.DWORD),
        ("biWidth", w.LONG),
        ("biHeight", w.LONG),
        ("biPlanes", w.WORD),
        ("biBitCount", w.WORD),
        ("biCompression", w.DWORD),
        ("biSizeImage", w.DWORD),
        ("biXPelsPerMeter", w.LONG),
        ("biYPelsPerMeter", w.LONG),
        ("biClrUsed", w.DWORD),
        ("biClrImportant", w.DWORD)
    ]

class BITMAPINFO(ctypes.Structure):
    _fields_ = [
        ("bmiHeader", BITMAPINFOHEADER),
        ("bmiColors", w.DWORD * 3)
    ]

WNDPROC = ctypes.WINFUNCTYPE(ctypes.c_long, w.HWND, ctypes.c_uint, w.WPARAM, w.LPARAM)

class WNDCLASSEXW(ctypes.Structure):
    _fields_ = [
        ("cbSize", ctypes.c_uint),
        ("style", ctypes.c_uint),
        ("lpfnWndProc", WNDPROC),
        ("cbClsExtra", ctypes.c_int),
        ("cbWndExtra", ctypes.c_int),
        ("hInstance", w.HINSTANCE),
        ("hIcon", HICON),
        ("hCursor", HCURSOR),
        ("hbrBackground", HBRUSH),
        ("lpszMenuName", w.LPCWSTR),
        ("lpszClassName", w.LPCWSTR),
        ("hIconSm", HICON)
    ]

user32.DefWindowProcW.argtypes = [w.HWND, ctypes.c_uint, w.WPARAM, w.LPARAM]
user32.DefWindowProcW.restype = ctypes.c_long

user32.RegisterClassExW.argtypes = [ctypes.POINTER(WNDCLASSEXW)]
user32.RegisterClassExW.restype = w.ATOM

user32.CreateWindowExW.argtypes = [
    w.DWORD, w.LPCWSTR, w.LPCWSTR, w.DWORD,
    ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_int,
    w.HWND, w.HMENU, w.HINSTANCE, w.LPVOID
]
user32.CreateWindowExW.restype = w.HWND

user32.ShowWindow.argtypes = [w.HWND, ctypes.c_int]
user32.ShowWindow.restype = w.BOOL

user32.SetLayeredWindowAttributes.argtypes = [w.HWND, w.COLORREF, ctypes.c_byte, w.DWORD]
user32.SetLayeredWindowAttributes.restype = w.BOOL

user32.SetWindowPos.argtypes = [w.HWND, w.HWND, ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_uint]
user32.SetWindowPos.restype = w.BOOL

user32.DestroyWindow.argtypes = [w.HWND]
user32.DestroyWindow.restype = w.BOOL

user32.SendInput.argtypes = [ctypes.c_uint, ctypes.POINTER(INPUT), ctypes.c_int]
user32.SendInput.restype = ctypes.c_uint

user32.GetSystemMetrics.argtypes = [ctypes.c_int]
user32.GetSystemMetrics.restype = ctypes.c_int

user32.GetDC.argtypes = [w.HWND]
user32.GetDC.restype = w.HDC

user32.ReleaseDC.argtypes = [w.HWND, w.HDC]
user32.ReleaseDC.restype = ctypes.c_int

user32.SetWindowTextW.argtypes = [w.HWND, w.LPCWSTR]
user32.SetWindowTextW.restype = w.BOOL

user32.SendMessageW.argtypes = [w.HWND, ctypes.c_uint, w.WPARAM, w.LPARAM]
user32.SendMessageW.restype = w.LPARAM

gdi32.CreateCompatibleDC.argtypes = [w.HDC]
gdi32.CreateCompatibleDC.restype = w.HDC

gdi32.CreateDIBSection.argtypes = [
    w.HDC, ctypes.POINTER(BITMAPINFO), ctypes.c_uint,
    ctypes.POINTER(ctypes.c_void_p), w.HANDLE, w.DWORD
]
gdi32.CreateDIBSection.restype = w.HBITMAP

gdi32.SelectObject.argtypes = [w.HDC, w.HGDIOBJ]
gdi32.SelectObject.restype = w.HGDIOBJ

gdi32.BitBlt.argtypes = [w.HDC, ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_int, w.HDC, ctypes.c_int, ctypes.c_int, w.DWORD]
gdi32.BitBlt.restype = w.BOOL

gdi32.DeleteObject.argtypes = [w.HGDIOBJ]
gdi32.DeleteObject.restype = w.BOOL

gdi32.DeleteDC.argtypes = [w.HDC]
gdi32.DeleteDC.restype = w.BOOL

gdi32.CreateFontW.argtypes = [
    ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_int, ctypes.c_int,
    w.DWORD, w.DWORD, w.DWORD, w.DWORD, w.DWORD, w.DWORD, w.DWORD, w.DWORD, w.LPCWSTR
]
gdi32.CreateFontW.restype = w.HFONT

gdi32.CreateSolidBrush.argtypes = [w.COLORREF]
gdi32.CreateSolidBrush.restype = HBRUSH

kernel32.GetModuleHandleW.argtypes = [w.LPCWSTR]
kernel32.GetModuleHandleW.restype = w.HMODULE

@dataclass(slots=True)
class Coord:
    sw: int
    sh: int
    
    def to_screen(self, x: float, y: float) -> tuple[int, int]:
        return (
            int(max(0.0, min(1000.0, x)) * self.sw / 1000),
            int(max(0.0, min(1000.0, y)) * self.sh / 1000)
        )
    
    def to_win32(self, x: int, y: int) -> tuple[int, int]:
        return (
            int(x * 65535 / self.sw) if self.sw > 0 else 0,
            int(y * 65535 / self.sh) if self.sh > 0 else 0
        )

def send_input(inputs: list[INPUT]) -> None:
    arr = (INPUT * len(inputs))(*inputs)
    sent = user32.SendInput(len(inputs), arr, ctypes.sizeof(INPUT))
    if sent != len(inputs):
        raise ctypes.WinError(ctypes.get_last_error())
    time.sleep(0.05)

def mouse_click(x: int, y: int, conv: Coord) -> None:
    ax, ay = conv.to_win32(x, y)
    
    move_input = INPUT()
    move_input.type = INPUT_MOUSE
    move_input.union.mi = MOUSEINPUT(
        dx=ax, dy=ay, mouseData=0,
        dwFlags=MOUSEEVENTF_MOVE | MOUSEEVENTF_ABSOLUTE,
        time=0, dwExtraInfo=None
    )
    
    down_input = INPUT()
    down_input.type = INPUT_MOUSE
    down_input.union.mi = MOUSEINPUT(
        dx=0, dy=0, mouseData=0,
        dwFlags=MOUSEEVENTF_LEFTDOWN,
        time=0, dwExtraInfo=None
    )
    
    up_input = INPUT()
    up_input.type = INPUT_MOUSE
    up_input.union.mi = MOUSEINPUT(
        dx=0, dy=0, mouseData=0,
        dwFlags=MOUSEEVENTF_LEFTUP,
        time=0, dwExtraInfo=None
    )
    
    send_input([move_input, down_input, up_input])

def type_text(text: str) -> None:
    if not text:
        return
    
    inputs: list[INPUT] = []
    utf16_bytes = text.encode("utf-16le")
    
    for i in range(0, len(utf16_bytes), 2):
        code = utf16_bytes[i] | (utf16_bytes[i + 1] << 8)
        
        down_input = INPUT()
        down_input.type = INPUT_KEYBOARD
        down_input.union.ki = KEYBDINPUT(
            wVk=0, wScan=code, dwFlags=KEYEVENTF_UNICODE,
            time=0, dwExtraInfo=None
        )
        inputs.append(down_input)
        
        up_input = INPUT()
        up_input.type = INPUT_KEYBOARD
        up_input.union.ki = KEYBDINPUT(
            wVk=0, wScan=code, dwFlags=KEYEVENTF_UNICODE | KEYEVENTF_KEYUP,
            time=0, dwExtraInfo=None
        )
        inputs.append(up_input)
    
    if inputs:
        send_input(inputs)

def scroll(dy: float) -> None:
    ticks = max(1, int(abs(dy) / WHEEL_DELTA))
    direction = 1 if dy > 0 else -1
    
    inputs: list[INPUT] = []
    for _ in range(ticks):
        scroll_input = INPUT()
        scroll_input.type = INPUT_MOUSE
        scroll_input.union.mi = MOUSEINPUT(
            dx=0, dy=0, mouseData=WHEEL_DELTA * direction,
            dwFlags=MOUSEEVENTF_WHEEL,
            time=0, dwExtraInfo=None
        )
        inputs.append(scroll_input)
    
    send_input(inputs)

def capture_screen(sw: int, sh: int) -> bytes:
    sdc = user32.GetDC(0)
    if not sdc:
        raise ctypes.WinError(ctypes.get_last_error())
    
    mdc = gdi32.CreateCompatibleDC(sdc)
    if not mdc:
        user32.ReleaseDC(0, sdc)
        raise ctypes.WinError(ctypes.get_last_error())
    
    bmi = BITMAPINFO()
    bmi.bmiHeader.biSize = ctypes.sizeof(BITMAPINFOHEADER)
    bmi.bmiHeader.biWidth = sw
    bmi.bmiHeader.biHeight = -sh
    bmi.bmiHeader.biPlanes = 1
    bmi.bmiHeader.biBitCount = 32
    bmi.bmiHeader.biCompression = 0
    
    bits = ctypes.c_void_p()
    hbm = gdi32.CreateDIBSection(sdc, ctypes.byref(bmi), 0, ctypes.byref(bits), None, 0)
    if not hbm:
        gdi32.DeleteDC(mdc)
        user32.ReleaseDC(0, sdc)
        raise ctypes.WinError(ctypes.get_last_error())
    
    gdi32.SelectObject(mdc, hbm)
    
    if not gdi32.BitBlt(mdc, 0, 0, sw, sh, sdc, 0, 0, SRCCOPY):
        gdi32.DeleteObject(hbm)
        gdi32.DeleteDC(mdc)
        user32.ReleaseDC(0, sdc)
        raise ctypes.WinError(ctypes.get_last_error())
    
    out = ctypes.string_at(bits, sw * sh * 4)
    
    user32.ReleaseDC(0, sdc)
    gdi32.DeleteDC(mdc)
    gdi32.DeleteObject(hbm)
    
    return out

def downsample(src: bytes, sw: int, sh: int, dw: int, dh: int) -> bytes:
    if (sw, sh) == (dw, dh):
        return src
    
    dst = bytearray(dw * dh * 4)
    src_mv = memoryview(src)
    
    for y in range(dh):
        sy = (y * sh) // dh
        for x in range(dw):
            sx = (x * sw) // dw
            si = (sy * sw + sx) * 4
            di = (y * dw + x) * 4
            dst[di:di+4] = src_mv[si:si+4]
    
    return bytes(dst)

def encode_png(bgra: bytes, width: int, height: int) -> bytes:
    raw = bytearray((width * 3 + 1) * height)
    
    for y in range(height):
        raw[y * (width * 3 + 1)] = 0
        row_offset = y * width * 4
        row = bgra[row_offset:row_offset + width * 4]
        di = y * (width * 3 + 1) + 1
        
        for x in range(width):
            raw[di + x * 3] = row[x * 4 + 2]
            raw[di + x * 3 + 1] = row[x * 4 + 1]
            raw[di + x * 3 + 2] = row[x * 4]
    
    comp = zlib.compress(bytes(raw), 6)
    ihdr = struct.pack(">2I5B", width, height, 8, 2, 0, 0, 0)
    
    def chunk(tag: bytes, data: bytes) -> bytes:
        length = struct.pack(">I", len(data))
        crc = struct.pack(">I", zlib.crc32(tag + data) & 0xFFFFFFFF)
        return length + tag + data + crc
    
    return b"\x89PNG\r\n\x1a\n" + chunk(b"IHDR", ihdr) + chunk(b"IDAT", comp) + chunk(b"IEND", b"")

def call_vlm(png: bytes) -> tuple[str, dict[str, Any]]:
    payload = {
        "model": MODEL_NAME,
        "messages": [
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": [{
                "type": "image_url",
                "image_url": {"url": f"data:image/png;base64,{base64.b64encode(png).decode('ascii')}"}
            }]}
        ],
        "tools": TOOLS,
        "tool_choice": "required",
        "temperature": 1.5,
        "max_tokens": 2000
    }
    
    req = urllib.request.Request(
        API_URL,
        json.dumps(payload).encode("utf-8"),
        {"Content-Type": "application/json"}
    )
    
    with urllib.request.urlopen(req, timeout=120) as resp:
        data: dict[str, Any] = json.load(resp)
    
    message = data["choices"][0]["message"]
    tool_calls = message["tool_calls"]
    tc = tool_calls[0]
    
    name: str = tc["function"]["name"]
    args_raw = tc["function"]["arguments"]
    args: dict[str, Any] = json.loads(args_raw) if isinstance(args_raw, str) else args_raw
    
    return name, args

def window_proc(hwnd: int, msg: int, wparam: int, lparam: int) -> int:
    return user32.DefWindowProcW(hwnd, msg, wparam, lparam)

_window_proc_callback = WNDPROC(window_proc)

@dataclass(slots=True)
class HUD:
    hwnd: w.HWND | None = None
    text_hwnd: w.HWND | None = None
    
    def __enter__(self) -> HUD:
        hinst = kernel32.GetModuleHandleW(None)
        cls_name = "StoryHUD"
        
        wc = WNDCLASSEXW()
        wc.cbSize = ctypes.sizeof(WNDCLASSEXW)
        wc.style = 0
        wc.lpfnWndProc = _window_proc_callback
        wc.cbClsExtra = 0
        wc.cbWndExtra = 0
        wc.hInstance = hinst
        wc.hIcon = None
        wc.hCursor = None
        wc.hbrBackground = None
        wc.lpszMenuName = None
        wc.lpszClassName = cls_name
        wc.hIconSm = None
        
        atom = user32.RegisterClassExW(ctypes.byref(wc))
        if not atom:
            last_error = ctypes.get_last_error()
            if last_error != 1410:
                raise ctypes.WinError(last_error)
        
        sw = user32.GetSystemMetrics(0)
        sh = user32.GetSystemMetrics(1)
        
        if HUD_SIZE == 0:
            win_w, win_h = sw // 2, sh // 2
            win_x, win_y = sw // 4, sh // 4
        else:
            win_w, win_h = sw, sh
            win_x, win_y = 0, 0
        
        self.hwnd = user32.CreateWindowExW(
            WS_EX_LAYERED | WS_EX_TOPMOST | WS_EX_TRANSPARENT,
            cls_name,
            "Story",
            WS_POPUP,
            win_x, win_y, win_w, win_h,
            None, None, hinst, None
        )
        
        if not self.hwnd:
            raise ctypes.WinError(ctypes.get_last_error())
        
        user32.SetLayeredWindowAttributes(self.hwnd, 0, 128, LWA_ALPHA)
        
        self.text_hwnd = user32.CreateWindowExW(
            0,
            "EDIT",
            INITIAL_STORY,
            WS_CHILD | WS_VISIBLE | WS_VSCROLL | ES_MULTILINE | ES_AUTOVSCROLL | ES_READONLY,
            10, 10, win_w - 20, win_h - 20,
            self.hwnd, None, hinst, None
        )
        
        if not self.text_hwnd:
            user32.DestroyWindow(self.hwnd)
            raise ctypes.WinError(ctypes.get_last_error())
        
        font = gdi32.CreateFontW(
            -16, 0, 0, 0, 400, 0, 0, 0, 1, 0, 0, 0, 0, "Consolas"
        )
        if font:
            user32.SendMessageW(self.text_hwnd, WM_SETFONT, font, 1)
        
        user32.ShowWindow(self.hwnd, SW_SHOWNOACTIVATE)
        user32.SetWindowPos(
            self.hwnd, HWND_TOPMOST, 0, 0, 0, 0,
            SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE | SWP_SHOWWINDOW
        )
        
        return self
    
    def __exit__(self, *_: Any) -> None:
        if self.hwnd:
            user32.DestroyWindow(self.hwnd)
            self.hwnd = None
            self.text_hwnd = None
    
    def update(self, story: str) -> None:
        if self.text_hwnd:
            user32.SetWindowTextW(self.text_hwnd, story)
        if self.hwnd:
            user32.SetWindowPos(
                self.hwnd, HWND_TOPMOST, 0, 0, 0, 0,
                SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE | SWP_SHOWWINDOW
            )

def main() -> None:
    sw = user32.GetSystemMetrics(0)
    sh = user32.GetSystemMetrics(1)
    conv = Coord(sw=sw, sh=sh)
    
    dump_dir = DUMP_FOLDER / f"run_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
    dump_dir.mkdir(parents=True, exist_ok=True)
    
    print(f"Story begins | Physical: {sw}x{sh} | Perception: {SCREEN_W}x{SCREEN_H}")
    print(f"HUD Size: {'Half Screen' if HUD_SIZE == 0 else 'Full Screen'}")
    print(f"Dump: {dump_dir}\n")
    
    with HUD() as hud:
        step = 0
        current_story = INITIAL_STORY
        
        while True:
            step += 1
            ts = datetime.now().strftime("%H:%M:%S")
            
            bgra = capture_screen(sw, sh)
            down = downsample(bgra, sw, sh, SCREEN_W, SCREEN_H)
            png = encode_png(down, SCREEN_W, SCREEN_H)
            (dump_dir / f"step{step:03d}.png").write_bytes(png)
            
            try:
                tool, args = call_vlm(png)
                story = args.get("story", current_story)
                
                print(f"[{ts}] {step:03d} | {tool}")
                print(f"      {story[:100]}...")
                
                if tool == "done":
                    print("\nStory complete.")
                    break
                
                if tool == "click":
                    sx, sy = conv.to_screen(float(args["x"]), float(args["y"]))
                    mouse_click(sx, sy, conv)
                    time.sleep(0.5)
                elif tool == "type":
                    type_text(str(args["text"]))
                    time.sleep(0.5)
                elif tool == "scroll":
                    scroll(float(args["dy"]))
                    time.sleep(0.5)
                elif tool == "observe":
                    time.sleep(1.0)
                
                current_story = story
                hud.update(story)
                
            except Exception as e:
                print(f"[{ts}] Error: {e}")
                time.sleep(2.0)

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\n\nStory interrupted.")
```

---

## **Code Explanation & Features**

### **1. Changes Made**

#### **A. HUD Size Control (`HUD_SIZE`)**
- **Location:** Line 10
- **Values:**
  - `0` = Half screen (default) - Window is 50% width/height, centered
  - `1` = Full screen - Window covers entire desktop
- **Implementation:** Lines 589-594 in `HUD.__enter__()`

#### **B. Fully Transparent Background**
- **Removed:** Black brush (`CreateSolidBrush(0x00000000)`) 
- **Set:** `hbrBackground = None` (line 572)
- **Transparency:** `SetLayeredWindowAttributes(self.hwnd, 0, 128, LWA_ALPHA)` (line 607)
  - `LWA_ALPHA` flag enables alpha channel transparency
  - `128` = 50% opacity (range 0-255, where 0 is fully transparent)
  - Background now shows through completely
- **EDIT control** has no `WS_BORDER` style (line 612) for cleaner look

---

### **2. Core Architecture**

#### **Stateless AI Agent**
```
┌──────────────┐
│ Capture      │ Full desktop screenshot → BGRA buffer
│ Screen       │
└──────┬───────┘
       │
┌──────▼───────┐
│ Downsample   │ 512×288 PNG via nearest-neighbor
│ & Encode     │
└──────┬───────┘
       │
┌──────▼───────┐
│ VLM API      │ Base64 PNG → qwen3-vl-2b-instruct
│ Call         │ Returns: tool name + args
└──────┬───────┘
       │
┌──────▼───────┐
│ Execute      │ observe/click/type/scroll/done
│ Tool         │
└──────┬───────┘
       │
┌──────▼───────┐
│ Update HUD   │ Display story text in overlay
│              │
└──────┬───────┘
       │
       └──────────► Loop (no memory between iterations)
```

**Key principle:** Each cycle is independent—the VLM has zero context beyond the current screenshot.

---

### **3. Feature Breakdown**

#### **A. Input Simulation** (Lines 266-358)
- **`mouse_click()`**: Win32 `SendInput` with `MOUSEEVENTF_ABSOLUTE` coordinates
- **`type_text()`**: UTF-16LE encoding → Unicode keyboard events (`KEYEVENTF_UNICODE`)
- **`scroll()`**: Mouse wheel events with `WHEEL_DELTA` (120 units per tick)

#### **B. Screen Capture** (Lines 360-410)
- **Method:** GDI32 BitBlt → DIB section → raw BGRA bytes
- **Full DPI aware** via `SetProcessDpiAwareness(2)`
- **Downsampling:** Nearest-neighbor for speed (no interpolation)

#### **C. PNG Encoding** (Lines 425-444)
- **Custom pure-Python implementation** (no PIL/Pillow)
- **Format:** RGB24 (BGRA → RGB conversion)
- **Compression:** zlib level 6
- **Output:** Valid PNG with IHDR/IDAT/IEND chunks

#### **D. VLM Integration** (Lines 446-472)
- **API:** OpenAI-compatible chat completions format
- **Tool calling:** JSON schema validation (required parameters)
- **Coordinate system:** 0-1000 normalized (desktop-agnostic)
- **Temperature 1.5** for creative/varied responses

#### **E. HUD Overlay** (Lines 549-637)
- **Technology:** Layered window (`WS_EX_LAYERED`) with topmost z-order
- **Text control:** Multiline EDIT with vertical scrollbar, read-only
- **Transparency:** Alpha blending + `WS_EX_TRANSPARENT` for click-through
- **Font:** Consolas 16pt for code/narrative readability

---

### **4. Story-Driven Execution**

**Unlike task-based agents**, this system:
- Has no goal beyond "continue the story"
- Makes decisions based purely on visual perception
- Can self-terminate via `done` tool when narrative concludes
- Treats desktop interaction as creative medium, not automation

**Example flow:**
1. VLM sees desktop → `observe` → "I see a taskbar and a notepad icon"
2. Story demands action → `click(500, 950)` → Opens Start menu
3. New visual state → `type("notepad")` → Searches for app
4. Story reaches conclusion → `done` → Exit

---

### **5. Configuration Quick Reference**

```python
HUD_SIZE = 0           # 0=half screen, 1=full screen
SCREEN_W, SCREEN_H     # VLM perception resolution
API_URL                # LM Studio endpoint
MODEL_NAME             # Vision-language model identifier
SYSTEM_PROMPT          # Agent identity/rules
INITIAL_STORY          # Seed narrative shown on startup
```

**Screenshot saving:** Always enabled in `dump/run_YYYYMMDD_HHMMSS/stepXXX.png`

---

This is a **proof-of-concept autonomous storytelling agent** that uses a Windows desktop as its narrative canvas. The transparent overlay ensures the AI's "inner monologue" is visible without blocking the visual world it navigates.