-- ══════════════════════════════════════════════════
-- NYX JOYSTICK v9 + BALL PREDICT · Volleyball Legends
-- Стик 1 + Стик 2 (круг с направлениями WASD) + кнопки направлений
-- Roblox (мобильный, Delta). Повторный запуск перезагружает скрипт.
-- ══════════════════════════════════════════════════

local CONFIG_FILE = "NyxJoystick.json"

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local WS = game:GetService("Workspace")
local lp = Players.LocalPlayer

if getgenv and getgenv().__NyxJoystickCleanup then
    pcall(getgenv().__NyxJoystickCleanup)
end

-- подстраховка: чистим остатки прошлого запуска, даже если cleanup не сработал
pcall(function() RunService:UnbindFromRenderStep("NyxJoystick") end)
do
        local roots = {
        game:GetService("CoreGui"),
        lp:WaitForChild("PlayerGui"),
    }

    if gethui then table.insert(roots, gethui()) end
    local cam = WS.CurrentCamera
    if cam then table.insert(roots, cam) end
    for _, root in ipairs(roots) do
        for _, ch in ipairs(root:GetChildren()) do
                        if ch.Name == "NyxJoystick"
                or ch.Name == "NyxHitboxContours"
                or ch.Name == "BPPredictLine"
                or ch.Name == "BPPredictMarker" then

                pcall(function() ch:Destroy() end)
            end
        end
    end
end

---------------------------------------------------------------- данные
local KEYS = {
    { id = "WA", text = "W+A", dir = Vector2.new(-1, -1), c = 0, r = 0 },
    { id = "W",  text = "W",   dir = Vector2.new(0, -1),  c = 1, r = 0 },
    { id = "WD", text = "W+D", dir = Vector2.new(1, -1),  c = 2, r = 0 },
    { id = "A",  text = "A",   dir = Vector2.new(-1, 0),  c = 0, r = 1 },
    { id = "D",  text = "D",   dir = Vector2.new(1, 0),   c = 2, r = 1 },
    { id = "SA", text = "S+A", dir = Vector2.new(-1, 1),  c = 0, r = 2 },
    { id = "S",  text = "S",   dir = Vector2.new(0, 1),   c = 1, r = 2 },
    { id = "SD", text = "S+D", dir = Vector2.new(1, 1),   c = 2, r = 2 },
}
local COLS = { 0.70, 0.80, 0.90 }
local ROWS = { 0.40, 0.60, 0.80 }

local PRESS_COLORS = {
    Color3.fromRGB(0, 170, 255),
    Color3.fromRGB(0, 220, 120),
    Color3.fromRGB(255, 70, 70),
    Color3.fromRGB(255, 255, 255),
    Color3.fromRGB(180, 90, 255),
    Color3.fromRGB(255, 190, 0),
}

-- сектора стика 2: угол по часовой стрелке от "вперёд"
local SECT = {
    { text = "W",   ang = 0,   diag = false },
    { text = "W+D", ang = 45,  diag = true },
    { text = "D",   ang = 90,  diag = false },
    { text = "S+D", ang = 135, diag = true },
    { text = "S",   ang = 180, diag = false },
    { text = "S+A", ang = 225, diag = true },
    { text = "A",   ang = 270, diag = false },
    { text = "W+A", ang = 315, diag = true },
}

local function dirOf(angDeg)
    local r = math.rad(angDeg)
    return Vector2.new(math.sin(r), -math.cos(r))
end

local function angleOf(dir)
    return math.deg(math.atan2(dir.X, -dir.Y)) % 360
end

-- n = 8 или 4; prev = текущий сектор; hys = запас в градусах против дрожания на границе
local function sectorOf(dir, n, prev, hys)
    local a = angleOf(dir)
    local step = 360 / n
    if prev and (n == 8 or not SECT[prev].diag) then
        local diff = math.abs((a - SECT[prev].ang + 180) % 360 - 180)
        if diff <= step / 2 + hys then return prev end
    end
    local idx = math.floor((a + step / 2) / step) % n
    return idx * (8 / n) + 1
end

local function K(id, s) return "B_" .. id .. "_" .. s end

local DEFAULT = {
    DirectionalJumpOn = 0,
    PlayerLinesOn = 0,
    PlayerLinesDistance = 50,
    -- стик 1
    On = 1,
    Size = 170, X = 0.14, Y = 0.72,
    Deadzone = 0.04, Opacity = 0.55,
    Adaptive = 1, Follow = 1, TapDir = 0,
    -- стик 2: поведение
    S2_On = 0,
    S2_Size = 200, S2_X = 0.38, S2_Y = 0.66,
    S2_Deadzone = 0.1, S2_Adaptive = 0, S2_Follow = 0, S2_TapDir = 1,
    S2_Snap = 1, S2_Dirs = 8, S2_Hys = 4,
    -- стик 2: вид
    S2_Opacity = 0.6, S2_Round = 0.5, S2_Stroke = 1, S2_StrokeW = 2,
    S2_Letters = 1, S2_LetterSize = 0.24, S2_DiagScale = 0.6,
    S2_LetterDist = 0.72, S2_LetterOp = 0.9, S2_Lines = 0,
    S2_Knob = 0.42, S2_KnobSnap = 0,
    S2_Color = 1,
    PointOn = 1, -- точка в центре (джойстик 1 и 2)
    -- кнопки
    BtnSize = 60, BtnOpacity = 0.55, BtnRound = 0.2,
    BtnLabels = 1, BtnStroke = 1, BtnLatch = 0, BtnColor = 1,
    -- предикт
    PredictOn = 1, RayLength = 80,
    -- оптимизация (1 = пункт включён, то есть этот вид нагрузки убирается)
    OptOn = 1, OptShadows = 1, OptAtmos = 1, OptPost = 1, OptReflect = 1,
    OptWater = 1, OptQuality = 1, OptEffects = 1, OptDecals = 1, OptPurge = 0,
    OptMeshTex = 0, OptMeshFid = 1, OptSounds = 0, OptFpsOn = 1, OptFps = 60,
    OptGC = 1, OptMemLimit = 1400,
    LineWidth = 0.2, MarkerSize = 1.5,
    ColorR = 0, ColorG = 255, ColorB = 255,
    -- хитбоксы
    HitboxOn = 0,
    HitboxSize = 6,
    HitboxFillTransparency = 1,
    HitboxR = 0,
    HitboxG = 255,
    HitboxB = 255,
    GreySkyOn = 0,
    NoShadowsOn = 0,
    WorldSaturation = 0,
    WorldTintOn = 0,
    WorldTintR = 255,
    WorldTintG = 255,
    WorldTintB = 255,
    HitboxRainbowOn = 0,
    HitboxRainbowPeriod = 8,
    HitboxRainbowSaturation = 1,
    HitboxRainbowBrightness = 1,
    -- интерфейс
    GearX = 0.92, GearY = 0.2,
    PanelX = 0.5, PanelY = 0.5,
}
for _, k in ipairs(KEYS) do
    DEFAULT[K(k.id, "On")] = 1
    DEFAULT[K(k.id, "X")] = COLS[k.c + 1]
    DEFAULT[K(k.id, "Y")] = ROWS[k.r + 1]
    DEFAULT[K(k.id, "Scale")] = 1
end

-- Общие пользовательские цвета: хранятся числами в существующем JSON.
for index, packed in ipairs({
    0xFF7096,
    0x70D6FF,
    0xB388FF,
    0xFFFFFF,
}) do
    DEFAULT["CustomColor" .. index] = packed
end

DEFAULT.HitboxCustomCycle = 0

for index, rgb in ipairs({
    { 255, 70, 100 },
    { 0, 220, 255 },
    { 170, 80, 255 },
}) do
    DEFAULT["Cycle" .. index .. "R"] = rgb[1]
    DEFAULT["Cycle" .. index .. "G"] = rgb[2]
    DEFAULT["Cycle" .. index .. "B"] = rgb[3]
end

---------------------------------------------------------------- конфиг
local cfg = {}
for k, v in pairs(DEFAULT) do cfg[k] = v end

local function loadCfg()
    if isfile and readfile and isfile(CONFIG_FILE) then
        local ok, data = pcall(function()
            return HttpService:JSONDecode(readfile(CONFIG_FILE))
        end)
        if ok and type(data) == "table" then
            for k in pairs(DEFAULT) do
                if type(data[k]) == "number" then cfg[k] = data[k] end
            end
        end
    end
end

local function saveCfg()
    if writefile then
        pcall(writefile, CONFIG_FILE, HttpService:JSONEncode(cfg))
    end
end

loadCfg()

---------------------------------------------------------------- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "NyxJoystick"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = false
gui.DisplayOrder = 999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local okParent = pcall(function()
    gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
end)
if not okParent or not gui.Parent then
    gui.Parent = lp:WaitForChild("PlayerGui")
end

local DARK = Color3.fromRGB(20, 20, 20)
local BLUE = Color3.fromRGB(0, 170, 255)
local WHITE = Color3.new(1, 1, 1)
local GREY = Color3.fromRGB(55, 55, 55)
local ON = Color3.fromRGB(0, 120, 190)
local GREEN = Color3.fromRGB(0, 140, 90)
local YELLOW = Color3.fromRGB(255, 200, 0)
local KNOB = Color3.fromRGB(240, 240, 240)
local LETTER_IDLE = Color3.fromRGB(215, 215, 215)

local function round(parent, radius)
    local c = Instance.new("UICorner", parent)
    c.CornerRadius = radius or UDim.new(1, 0)
    return c
end

local function stroke(parent, color, transparency, thickness)
    local s = Instance.new("UIStroke", parent)
    s.Color = color
    s.Transparency = transparency
    s.Thickness = thickness
    return s
end

local function pressColor(idx)
    return PRESS_COLORS[math.clamp(math.floor(idx + 0.5), 1, #PRESS_COLORS)]
end

local editMode = false
local selectMode = false
local selId = KEYS[2].id
local pressed = {}
local onSelect = function() end
local applyLayout, applyVisual

---------------------------------------------------------------- ввод: общие хелперы
local conns = {}

local function isPress(i)
    return i.UserInputType == Enum.UserInputType.Touch
        or i.UserInputType == Enum.UserInputType.MouseButton1
end

local function bindDrag(obj, onBegin, onMove, onEnd)
    local cur
    table.insert(conns, obj.InputBegan:Connect(function(i)
        if isPress(i) and not cur then
            if onBegin and onBegin(i) == false then return end
            cur = i
            onMove(i)
        end
    end))
    table.insert(conns, UIS.InputChanged:Connect(function(i)
        if cur and (i == cur or (cur.UserInputType == Enum.UserInputType.MouseButton1
            and i.UserInputType == Enum.UserInputType.MouseMovement)) then
            onMove(i)
        end
    end))
    table.insert(conns, UIS.InputEnded:Connect(function(i)
        if i == cur then
            cur = nil
            if onEnd then onEnd(i) end
        end
    end))
end

-- "Умный" тап для меню: срабатывает, только если палец почти не сдвинулся
-- и список под ним не прокрутился. Прокрутка меню ничего не нажимает.
local function onTap(obj, fn)
    local scroller = obj:FindFirstAncestorOfClass("ScrollingFrame")
    local tracking, startPos, startCanvas
    table.insert(conns, obj.InputBegan:Connect(function(i)
        if isPress(i) and not tracking then
            tracking = i
            startPos = Vector2.new(i.Position.X, i.Position.Y)
            startCanvas = scroller and scroller.CanvasPosition or Vector2.zero
        end
    end))
    table.insert(conns, UIS.InputEnded:Connect(function(i)
        if i == tracking then
            tracking = nil
            local moved = (Vector2.new(i.Position.X, i.Position.Y) - startPos).Magnitude
            local scrolled = scroller and (scroller.CanvasPosition - startCanvas).Magnitude or 0
            if moved < 14 and scrolled < 3 then fn(i) end
        end
    end))
end

local function objCenter(o)
    return o.AbsolutePosition + o.AbsoluteSize / 2
end

local function clampPos(kx, ky, size)
    local v = gui.AbsoluteSize
    if v.X <= 0 or v.Y <= 0 then return end
    local r = size / 2
    cfg[kx] = math.clamp(cfg[kx], r / v.X, 1 - r / v.X)
    cfg[ky] = math.clamp(cfg[ky], r / v.Y, 1 - r / v.Y)
end

local function makeMover(obj, kx, ky, selectId)
    local off = Vector2.zero
    bindDrag(obj,
        function(i)
            if not editMode then return false end
            if selectId then
                selId = selectId
                onSelect()
            end
            off = objCenter(obj) - Vector2.new(i.Position.X, i.Position.Y)
        end,
        function(i)
            if not editMode then return end
            local v = gui.AbsoluteSize
            local p = Vector2.new(i.Position.X, i.Position.Y) + off
            cfg[kx] = p.X / v.X
            cfg[ky] = p.Y / v.Y
            applyLayout()
        end,
        saveCfg)
end

---------------------------------------------------------------- фабрика стиков
-- p = "" для стика 1, "S2_" для стика 2 (круг с направлениями)
local function newStick(p, compass)
    local S = { axis = Vector2.zero, sector = nil, origin = Vector2.zero }
    local function g(n) return cfg[p .. n] end

    local base = Instance.new("Frame")
    base.Name = compass and "Stick2Base" or "Base"
    base.AnchorPoint = Vector2.new(0.5, 0.5)
    base.BackgroundColor3 = DARK
    base.BorderSizePixel = 0
    base.Active = true
    base.Parent = gui
    local corner = round(base)
    local baseStroke = stroke(base, WHITE, 0.5, 2)

    local lines, labels = {}, {}

    if compass then
        -- разделители секторов (по желанию)
        for k = 1, 4 do
            local l = Instance.new("Frame")
            l.AnchorPoint = Vector2.new(0.5, 0.5)
            l.Position = UDim2.fromScale(0.5, 0.5)
            l.BackgroundColor3 = WHITE
            l.BorderSizePixel = 0
            l.ZIndex = 2
            l.Parent = base
            lines[k] = l
        end

        -- буквы: только текст, без фона
        for i, sec in ipairs(SECT) do
            local t = Instance.new("TextLabel")
            t.AnchorPoint = Vector2.new(0.5, 0.5)
            t.BackgroundTransparency = 1
            t.BorderSizePixel = 0
            t.Font = Enum.Font.GothamBold
            t.TextScaled = true
            t.TextColor3 = LETTER_IDLE
            t.Text = sec.text
            t.ZIndex = 5
            t.Parent = base
            labels[i] = t
        end
    end

    -- ручка (точка в центре, как в стике 1)
    local knob = Instance.new("Frame")
    knob.Name = "Knob"
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = UDim2.fromScale(0.5, 0.5)
    knob.BackgroundColor3 = KNOB
    knob.BorderSizePixel = 0
    knob.ZIndex = 7
    knob.Parent = base
    round(knob)

    function S.visual()
        local o = g("Opacity")
        if editMode then o = math.max(o, 0.45) end
        base.BackgroundTransparency = 1 - o
        knob.BackgroundTransparency = 1 - math.min(1, o + 0.25)

        if not compass then
            baseStroke.Color = editMode and BLUE or WHITE
            baseStroke.Transparency = editMode and 0 or (1 - math.min(1, o + 0.1))
            knob.Visible = cfg.PointOn == 1 or editMode
            return
        end

        local col = pressColor(g("Color"))

        baseStroke.Enabled = g("Stroke") == 1 or editMode
        baseStroke.Thickness = g("StrokeW")
        baseStroke.Color = editMode and BLUE or WHITE
        baseStroke.Transparency = editMode and 0 or (1 - math.min(1, o + 0.1))

        knob.Visible = cfg.PointOn == 1 or editMode

        local lop = g("LetterOp")
        if editMode then lop = math.max(lop, 0.45) end
        local showText = g("Letters") == 1 or editMode
        for i, lab in ipairs(labels) do
            if not showText then
                lab.TextTransparency = 1
            elseif S.sector == i then
                lab.TextTransparency = 0
                lab.TextColor3 = col
            else
                lab.TextTransparency = 1 - lop
                lab.TextColor3 = LETTER_IDLE
            end
        end

        for _, l in ipairs(lines) do
            l.BackgroundTransparency = 1 - math.min(1, o * 0.9)
        end
    end

    function S.layout()
        clampPos(p .. "X", p .. "Y", g("Size"))
        local s = g("Size")
        base.Visible = g("On") == 1
        base.Size = UDim2.fromOffset(s, s)
        base.Position = UDim2.fromScale(g("X"), g("Y"))

        if not compass then
            local k = math.floor(s * 0.42)
            knob.Size = UDim2.fromOffset(k, k)
            S.visual()
            return
        end

        corner.CornerRadius = UDim.new(g("Round"), 0)
        local k = math.floor(s * g("Knob"))
        knob.Size = UDim2.fromOffset(k, k)

        local r = s / 2
        local n = g("Dirs")

        -- буквы: основные (W A S D) обычные, диагонали меньше
        local ls = s * g("LetterSize")
        local ds = g("DiagScale")
        for i, sec in ipairs(SECT) do
            local lab = labels[i]
            lab.Visible = (n == 8) or not sec.diag
            if sec.diag then
                local h = ls * ds
                lab.Size = UDim2.fromOffset(h * 2.4, h)
            else
                lab.Size = UDim2.fromOffset(ls, ls)
            end
            local v = dirOf(sec.ang)
            local d = r * g("LetterDist")
            lab.Position = UDim2.new(0.5, v.X * d, 0.5, v.Y * d)
        end

        -- разделители
        local angles = (n == 8) and { 22.5, 67.5, 112.5, 157.5 } or { 45, 135 }
        for k2 = 1, 4 do
            local l = lines[k2]
            if angles[k2] and g("Lines") == 1 then
                l.Visible = true
                l.Rotation = angles[k2]
                l.Size = UDim2.fromOffset(2, s - 6)
            else
                l.Visible = false
            end
        end

        S.visual()
    end

    function S.reset()
        S.axis = Vector2.zero
        knob.Position = UDim2.fromScale(0.5, 0.5)
        S.sector = nil
        S.visual()
    end

    local function update(input)
        local radius = base.AbsoluteSize.X / 2
        if radius <= 0 then return end
        local pos = Vector2.new(input.Position.X, input.Position.Y)
        local delta = pos - S.origin

        -- в режиме «направление по касанию» нейтраль не двигается
        if g("TapDir") ~= 1 and g("Follow") == 1 and delta.Magnitude > radius then
            S.origin = pos - delta.Unit * radius
            delta = pos - S.origin
        end

        local mag = math.min(delta.Magnitude, radius)
        local dir = delta.Magnitude > 0 and delta.Unit or Vector2.zero

        local newSector = nil
        if mag / radius < g("Deadzone") then
            S.axis = Vector2.zero
        else
            S.axis = dir
            if compass then
                newSector = sectorOf(dir, g("Dirs"), S.sector, g("Hys"))
                if g("Snap") == 1 then
                    S.axis = dirOf(SECT[newSector].ang)
                end
            end
        end

        local kdir = dir
        if compass and g("KnobSnap") == 1 and newSector then
            kdir = dirOf(SECT[newSector].ang)
        end
        knob.Position = UDim2.new(0.5, kdir.X * mag, 0.5, kdir.Y * mag)

        if compass and newSector ~= S.sector then
            S.sector = newSector
            S.visual()
        end
    end

    bindDrag(base,
        function(i)
            if editMode or g("On") ~= 1 then return false end
            if g("TapDir") == 1 then
                S.origin = objCenter(base) -- нейтраль = центр круга, касание сразу задаёт направление
            elseif g("Adaptive") == 1 then
                S.origin = Vector2.new(i.Position.X, i.Position.Y)
            else
                S.origin = objCenter(base)
            end
        end,
        update,
        S.reset)

    makeMover(base, p .. "X", p .. "Y")
    return S
end

local stick1 = newStick("", false)
local stick2 = newStick("S2_", true)

---------------------------------------------------------------- кнопки направлений
local btns = {}
for _, k in ipairs(KEYS) do
    local f = Instance.new("Frame")
    f.Name = "Btn_" .. k.id
    f.AnchorPoint = Vector2.new(0.5, 0.5)
    f.BackgroundColor3 = DARK
    f.BorderSizePixel = 0
    f.Active = true
    f.Parent = gui
    local corner = round(f, UDim.new(0.2, 0))
    local st = stroke(f, WHITE, 0.5, 1.5)

    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1
    l.AnchorPoint = Vector2.new(0.5, 0.5)
    l.Position = UDim2.fromScale(0.5, 0.5)
    l.Size = UDim2.fromScale(0.7, 0.4)
    l.Font = Enum.Font.GothamBold
    l.TextScaled = true
    l.TextColor3 = WHITE
    l.Text = k.text
    l.Parent = f

    btns[k.id] = { frame = f, label = l, stroke = st, corner = corner, dir = k.dir, key = k }
end

local function btnVisual()
    local bo = cfg.BtnOpacity
    if editMode then bo = math.max(bo, 0.45) end
    local tBase = 1 - bo
    local tTop = 1 - math.min(1, bo * 1.4)
    local tLine = 1 - math.min(1, bo * 1.1)
    local col = pressColor(cfg.BtnColor)

    for id, b in pairs(btns) do
        local on = pressed[id]
        b.frame.BackgroundColor3 = on and col or DARK
        b.frame.BackgroundTransparency = on and tTop or tBase
        b.label.TextTransparency = tTop
        b.label.Visible = cfg.BtnLabels == 1 or editMode
        b.label.TextColor3 = (on and col == WHITE) and DARK or WHITE

        local picked = selectMode and id == selId
        b.stroke.Enabled = cfg.BtnStroke == 1 or editMode or picked
        b.stroke.Color = picked and YELLOW or (editMode and BLUE or WHITE)
        b.stroke.Transparency = (picked or editMode) and 0 or tLine
    end
end

local function btnPx(id)
    return math.floor(cfg.BtnSize * cfg[K(id, "Scale")] + 0.5)
end

local function btnLayout()
    for _, k in ipairs(KEYS) do
        local b = btns[k.id]
        local s = btnPx(k.id)
        clampPos(K(k.id, "X"), K(k.id, "Y"), s)
        b.frame.Size = UDim2.fromOffset(s, s)
        b.frame.Position = UDim2.fromScale(cfg[K(k.id, "X")], cfg[K(k.id, "Y")])
        b.frame.Visible = cfg[K(k.id, "On")] == 1
        b.corner.CornerRadius = UDim.new(cfg.BtnRound, 0)
    end
    btnVisual()
end

function applyLayout()
    stick1.layout()
    stick2.layout()
    btnLayout()
end

function applyVisual()
    stick1.visual()
    stick2.visual()
    btnVisual()
end

local function clearButtons()
    pressed = {}
    applyVisual()
end

for _, k in ipairs(KEYS) do
    local f = btns[k.id].frame
    bindDrag(f,
        function()
            if editMode then return false end
            if cfg.BtnLatch == 1 then
                pressed[k.id] = (not pressed[k.id]) or nil
                applyVisual()
                return false
            end
            pressed[k.id] = true
            applyVisual()
        end,
        function() end,
        function()
            pressed[k.id] = nil
            applyVisual()
        end)
    makeMover(f, K(k.id, "X"), K(k.id, "Y"), k.id)
end

applyLayout()

---------------------------------------------------------------- движение
local curMove = Vector2.zero

-- приоритет: кнопки → стик 2 → стик 1
RunService:BindToRenderStep("NyxJoystick", Enum.RenderPriority.Input.Value + 1, function()
    local sum = Vector2.zero
    for id in pairs(pressed) do
        sum += btns[id].dir
    end

    if sum.Magnitude > 0 then
        curMove = sum.Unit
    elseif stick2.axis.Magnitude > 0 then
        curMove = stick2.axis
    else
        curMove = stick1.axis
    end

    local char = lp.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then
        hum:Move(Vector3.new(curMove.X, 0, curMove.Y), true) -- относительно камеры
    end
end)

-- прячем стоковый стик, прыжок остаётся
local hidden = {}
local alive = true

-- ранняя очистка: финальная версия ниже её перезапишет, но если скрипт упадёт посередине, эта останется
if getgenv then
    getgenv().__NyxJoystickCleanup = function()
        alive = false
        pcall(function() RunService:UnbindFromRenderStep("NyxJoystick") end)
        for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
        pcall(function() gui:Destroy() end)
    end
end
task.spawn(function()
    while alive do
        pcall(function()
            local pg = lp:FindFirstChild("PlayerGui")
            local tg = pg and pg:FindFirstChild("TouchGui")
            local tcf = tg and tg:FindFirstChild("TouchControlFrame")
            if tcf then
                for _, n in ipairs({ "ThumbstickFrame", "DynamicThumbstickFrame" }) do
                    local f = tcf:FindFirstChild(n)
                    if f and f.Visible then
                        hidden[f] = true
                        f.Visible = false
                    end
                end
            end
        end)
        task.wait(0.5)
    end
end)

---------------------------------------------------------------- шестерёнка (перетаскивается)
local gear = Instance.new("TextButton")
gear.Size = UDim2.fromOffset(44, 44)
gear.AnchorPoint = Vector2.new(0.5, 0.5)
gear.Position = UDim2.fromScale(cfg.GearX, cfg.GearY)
gear.BackgroundColor3 = DARK
gear.BackgroundTransparency = 0.4
gear.Text = "⚙"
gear.TextColor3 = WHITE
gear.TextSize = 24
gear.AutoButtonColor = false
gear.Parent = gui
round(gear)
stroke(gear, WHITE, 0.5, 2)

local gearMoved, gStart, gPos = false, Vector2.zero, Vector2.zero
bindDrag(gear,
    function(i)
        gearMoved = false
        gStart = Vector2.new(i.Position.X, i.Position.Y)
        gPos = Vector2.new(cfg.GearX, cfg.GearY)
    end,
    function(i)
        local d = Vector2.new(i.Position.X, i.Position.Y) - gStart
        if d.Magnitude > 6 then
            gearMoved = true
            local v = gui.AbsoluteSize
            cfg.GearX = math.clamp(gPos.X + d.X / v.X, 0.04, 0.96)
            cfg.GearY = math.clamp(gPos.Y + d.Y / v.Y, 0.06, 0.94)
            gear.Position = UDim2.fromScale(cfg.GearX, cfg.GearY)
        end
    end,
    function() if gearMoved then saveCfg() end end)

---------------------------------------------------------------- панель
local PANEL_W, PANEL_H = 300, 462
local menuStyle = {
    panel = Color3.fromRGB(20, 20, 20),
    row = Color3.fromRGB(35, 35, 35),
    edge = Color3.fromRGB(50, 50, 50),
    text = Color3.fromRGB(200, 200, 200),
    muted = Color3.fromRGB(150, 150, 150),
    off = Color3.fromRGB(60, 60, 60),
    on = Color3.fromRGB(60, 200, 100),
    switches = {},
}

function menuStyle.card(parent, y, height)
    local card = Instance.new("Frame")
    card.Position = UDim2.fromOffset(12, y)
    card.Size = UDim2.new(1, -24, 0, height)
    card.BackgroundColor3 = menuStyle.row
    card.BackgroundTransparency = 0.1
    card.BorderSizePixel = 0
    card.ZIndex = 11
    card.Parent = parent
    round(card, UDim.new(0, 6))
    return card
end

local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(PANEL_W, PANEL_H)
panel.AnchorPoint = Vector2.new(0.5, 0.5)
panel.Position = UDim2.fromScale(cfg.PanelX, cfg.PanelY)
panel.BackgroundColor3 = menuStyle.panel
panel.BackgroundTransparency = 0.05
panel.BorderSizePixel = 0
panel.Active = true
panel.Visible = false
panel.ZIndex = 10
panel.Parent = gui
round(panel, UDim.new(0, 10))
stroke(panel, menuStyle.edge, 0, 1)

local panelScale = Instance.new("UIScale", panel)
local function fitPanel()
    local v = gui.AbsoluteSize
    if v.X > 0 and v.Y > 0 then
        panelScale.Scale = math.clamp(math.min((v.X - 10) / PANEL_W, (v.Y - 10) / PANEL_H), 0.3, 1)
    end
end
fitPanel()

local function label(parent, text, y, size, xAlign)
    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1
    l.Position = UDim2.fromOffset(12, y)
    l.Size = UDim2.new(1, -24, 0, size or 18)
    l.Font = Enum.Font.GothamBold
    l.TextSize = 13
    l.TextColor3 = WHITE
    l.TextXAlignment = xAlign or Enum.TextXAlignment.Left
    l.Text = text
    l.ZIndex = 11
    l.Parent = parent
    return l
end

local pct = function(v) return math.floor(v * 100 + 0.5) .. "%" end
local px = function(v) return tostring(v) .. " px" end
local f2 = function(v) return string.format("%.2f", v) end
local f1 = function(v) return string.format("%.1f", v) end
local int = function(v) return tostring(math.floor(v + 0.5)) end
local r2 = function(v) return math.floor(v * 100 + 0.5) / 100 end

---------------- окошко подсказки (?)
local helpPopup = Instance.new("Frame")
helpPopup.Position = UDim2.fromOffset(12, 104)
helpPopup.Size = UDim2.new(1, -24, 0, 176)
helpPopup.BackgroundColor3 = menuStyle.row
helpPopup.BorderSizePixel = 0
helpPopup.Active = true
helpPopup.Visible = false
helpPopup.ZIndex = 30
helpPopup.Parent = panel
round(helpPopup, UDim.new(0, 10))
stroke(helpPopup, menuStyle.edge, 0, 1)

local popTitle = label(helpPopup, "", 8, 18)
popTitle.TextSize = 14
popTitle.TextColor3 = WHITE
popTitle.ZIndex = 31

local popBody = label(helpPopup, "", 30, 100)
popBody.Size = UDim2.new(1, -24, 1, -56)
popBody.Font = Enum.Font.Gotham
popBody.TextSize = 12
popBody.TextWrapped = true
popBody.TextYAlignment = Enum.TextYAlignment.Top
popBody.TextColor3 = Color3.fromRGB(225, 225, 225)
popBody.ZIndex = 31

local popHint = label(helpPopup, "нажми, чтобы закрыть", 154, 16, Enum.TextXAlignment.Right)
popHint.Font = Enum.Font.Gotham
popHint.TextSize = 10
popHint.TextColor3 = Color3.fromRGB(130, 130, 130)
popHint.ZIndex = 31

local helpOwner = nil
local function hideHelp()
    helpPopup.Visible = false
    helpOwner = nil
end
onTap(helpPopup, hideHelp)

local function showHelp(owner, name, text)
    if helpPopup.Visible and helpOwner == owner then return hideHelp() end
    helpOwner = owner
    popTitle.Text = name
    popBody.Text = text
    helpPopup.Visible = true
end

-- серый кружок со знаком вопроса
local function makeHelp(parent, x, y, name, text)
    local h = Instance.new("TextButton")
    h.Size = UDim2.fromOffset(22, 22)
    h.Position = UDim2.new(x.X.Scale, x.X.Offset, 0, y)
    h.BackgroundColor3 = menuStyle.edge
    h.BorderSizePixel = 0
    h.Text = "?"
    h.TextColor3 = Color3.fromRGB(190, 190, 190)
    h.Font = Enum.Font.GothamBold
    h.TextSize = 13
    h.AutoButtonColor = false
    h.ZIndex = 12
    h.Parent = parent
    round(h)
    onTap(h, function() showHelp(h, name, text) end)
    return h
end
local HELP_X = UDim2.new(1, -36, 0, 0)

---------------- ползунок: хватается только за ручку, тап по полосе ставит значение
local function makeSlider(parent, title, y, min, max, getv, setv, fmt)
    menuStyle.card(parent, y, 48)
    local lbl = label(parent, "", y + 3)
    lbl.Position = UDim2.fromOffset(22, y + 3)
    lbl.Size = UDim2.new(1, -66, 0, 18)
    lbl.Font = Enum.Font.Gotham
    lbl.TextColor3 = menuStyle.text

    local hit = Instance.new("Frame")
    hit.BackgroundTransparency = 1
    hit.Position = UDim2.fromOffset(24, y + 20)
    hit.Size = UDim2.new(1, -48, 0, 28)
    hit.ZIndex = 11
    hit.Parent = parent

    local track = Instance.new("Frame")
    track.Position = UDim2.new(0, 0, 0.5, -3)
    track.Size = UDim2.new(1, 0, 0, 6)
    track.BackgroundColor3 = menuStyle.off
    track.BorderSizePixel = 0
    track.ZIndex = 11
    track.Parent = hit
    round(track)

    local fill = Instance.new("Frame")
    fill.BackgroundColor3 = menuStyle.on
    fill.BorderSizePixel = 0
    fill.ZIndex = 12
    fill.Parent = track
    round(fill)

    local handle = Instance.new("Frame")
    handle.Size = UDim2.fromOffset(18, 18)
    handle.AnchorPoint = Vector2.new(0.5, 0.5)
    handle.BackgroundColor3 = WHITE
    handle.BorderSizePixel = 0
    handle.ZIndex = 13
    handle.Parent = track
    round(handle)

    -- расширенная зона захвата вокруг ручки
    local grab = Instance.new("Frame")
    grab.BackgroundTransparency = 1
    grab.AnchorPoint = Vector2.new(0.5, 0.5)
    grab.Position = UDim2.fromScale(0.5, 0.5)
    grab.Size = UDim2.fromOffset(40, 40)
    grab.Active = true -- только здесь касание не прокручивает меню
    grab.ZIndex = 14
    grab.Parent = handle

    local function refresh()
        local v = getv()
        local a = math.clamp((v - min) / (max - min), 0, 1)
        fill.Size = UDim2.fromScale(a, 1)
        handle.Position = UDim2.new(a, 0, 0.5, 0)
        local t = type(title) == "function" and title() or title
        lbl.Text = t .. ": " .. fmt(v)
    end

    local function setFromX(x)
        local a = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        setv(min + (max - min) * a)
        refresh()
    end

    bindDrag(grab, nil, function(i) setFromX(i.Position.X) end, saveCfg)
    onTap(hit, function(i) setFromX(i.Position.X); saveCfg() end)

    refresh()
    return refresh
end

---------------- заголовок панели (тащи, чтобы двигать)
local titleLabel = label(panel, "NyxJoystick", 5, 20, Enum.TextXAlignment.Center)
titleLabel.TextSize = 14
titleLabel.Active = true
do
    local divider = Instance.new("Frame")
    divider.AnchorPoint = Vector2.new(0.5, 0)
    divider.Position = UDim2.new(0.5, 0, 0, 27)
    divider.Size = UDim2.new(0.8, 0, 0, 1)
    divider.BackgroundColor3 = menuStyle.edge
    divider.BorderSizePixel = 0
    divider.ZIndex = 11
    divider.Parent = panel
end
local pStart, pPos = Vector2.zero, Vector2.zero
bindDrag(titleLabel,
    function(i)
        pStart = Vector2.new(i.Position.X, i.Position.Y)
        pPos = Vector2.new(cfg.PanelX, cfg.PanelY)
    end,
    function(i)
        local d = Vector2.new(i.Position.X, i.Position.Y) - pStart
        local v = gui.AbsoluteSize
        cfg.PanelX = math.clamp(pPos.X + d.X / v.X, 0.2, 0.8)
        cfg.PanelY = math.clamp(pPos.Y + d.Y / v.Y, 0.2, 0.8)
        panel.Position = UDim2.fromScale(cfg.PanelX, cfg.PanelY)
    end,
    saveCfg)

local function rowButton(parent, text, y, h)
    local b = Instance.new("TextButton")
    b.Position = UDim2.fromOffset(12, y)
    b.Size = UDim2.new(1, -50, 0, h or 32)
    b.BackgroundColor3 = menuStyle.row
    b.BackgroundTransparency = 0.1
    b.BorderSizePixel = 0
    b.Text = text
    b.TextColor3 = menuStyle.text
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.AutoButtonColor = true
    b.ZIndex = 11
    b.Parent = parent
    round(b, UDim.new(0, 6))
    return b
end

local refreshers = {}
local togList = {}
local refreshToggles
-- Как в Meitnerium Mini: параметры действуют до перезапуска.
local extras = {
    jump = cfg.DirectionalJumpOn == 1,
    lines = cfg.PlayerLinesOn == 1,
    distance = math.clamp(cfg.PlayerLinesDistance, 0, 100),
}

local OPTAPI = {
    refresh = function() end,
    fps = function() end,
    now = function() end,
    undoAll = function() end,
}

function menuStyle.switch(parent, text, y, height)
    local b = rowButton(parent, "", y, height)
    b.AutoButtonColor = false

    local caption = label(b, text, 0)
    caption.Position = UDim2.fromOffset(10, 0)
    caption.Size = UDim2.new(1, -66, 1, 0)
    caption.Font = Enum.Font.Gotham
    caption.TextSize = 12
    caption.TextColor3 = menuStyle.text
    caption.TextTruncate = Enum.TextTruncate.AtEnd
    caption.ZIndex = 12

    local track = Instance.new("Frame")
    track.Size = UDim2.fromOffset(40, 18)
    track.Position = UDim2.new(1, -50, 0.5, -9)
    track.BackgroundColor3 = menuStyle.off
    track.BorderSizePixel = 0
    track.ZIndex = 12
    track.Parent = b
    round(track)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(14, 14)
    knob.Position = UDim2.new(0, 3, 0.5, -7)
    knob.BackgroundColor3 = WHITE
    knob.BorderSizePixel = 0
    knob.ZIndex = 13
    knob.Parent = track
    round(knob)

    menuStyle.switches[b] = { caption = caption, track = track, knob = knob }
    return b
end

function menuStyle.setSwitch(b, enabled)
    local s = menuStyle.switches[b]
    if s.enabled == enabled then return end
    local color = enabled and menuStyle.on or menuStyle.off
    local position = enabled and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
    if s.enabled == nil then
        s.track.BackgroundColor3 = color
        s.knob.Position = position
    else
        local service = game:GetService("TweenService")
        local info = TweenInfo.new(0.15)
        service:Create(s.track, info, { BackgroundColor3 = color }):Play()
        service:Create(s.knob, info, { Position = position }):Play()
    end
    s.enabled = enabled
end

-- конструктор страницы: элементы встают друг под другом сами
local function newPage()
    local sf = Instance.new("ScrollingFrame")
    sf.BackgroundTransparency = 1
    sf.BorderSizePixel = 0
    sf.Position = UDim2.fromOffset(0, 104)
    sf.Size = UDim2.new(1, 0, 0, 258)
    sf.CanvasSize = UDim2.fromOffset(0, 0)
    sf.ScrollBarThickness = 4
    sf.ScrollBarImageColor3 = menuStyle.muted
    sf.ScrollingDirection = Enum.ScrollingDirection.Y
    sf.ZIndex = 11
    sf.Parent = panel

    local P = { frame = sf, y = 4 }

    function P.header(text)
        local l = label(sf, text, P.y + 2, 16)
        l.TextColor3 = WHITE
        l.TextSize = 12
        local divider = Instance.new("Frame")
        divider.Position = UDim2.fromOffset(12, P.y + 20)
        divider.Size = UDim2.new(1, -24, 0, 1)
        divider.BackgroundColor3 = menuStyle.edge
        divider.BorderSizePixel = 0
        divider.ZIndex = 11
        divider.Parent = sf
        P.y += 28
    end

    function P.slider(name, help, min, max, getv, setv, fmt, dyn)
        local refresh = makeSlider(sf, dyn or name, P.y, min, max, getv, setv, fmt)
        makeHelp(sf, HELP_X, P.y + 2, name, help)
        table.insert(refreshers, refresh)
        P.y += 54
        return refresh
    end

    function P.switch(name, help, fn)
        local b = menuStyle.switch(sf, name, P.y)
        makeHelp(sf, HELP_X, P.y + 5, name, help)
        onTap(b, fn)
        P.y += 38
        return b
    end

    function P.toggle(name, help, key, after)
        local b = P.switch(name, help, function()
            cfg[key] = 1 - cfg[key]
            if after then after() end
            applyLayout()
            refreshToggles()
            saveCfg()
        end)
        table.insert(togList, { btn = b, key = key })
        return b
    end

    function P.action(name, help, fn)
        local b = rowButton(sf, name, P.y)
        makeHelp(sf, HELP_X, P.y + 5, name, help)
        onTap(b, fn)
        P.y += 38
        return b
    end

    function P.palette(title, prefix)
        P.header(title)

        local function readColor()
            return Color3.fromRGB(
                math.clamp(cfg[prefix .. "R"], 0, 255),
                math.clamp(cfg[prefix .. "G"], 0, 255),
                math.clamp(cfg[prefix .. "B"], 0, 255)
            )
        end

        local function unpackColor(packed)
            return Color3.fromRGB(
                math.floor(packed / 65536) % 256,
                math.floor(packed / 256) % 256,
                packed % 256
            )
        end

        local function colorHex(color)
            return string.format(
                "%02X%02X%02X",
                math.floor(color.R * 255 + 0.5),
                math.floor(color.G * 255 + 0.5),
                math.floor(color.B * 255 + 0.5)
            )
        end

        local selectedSlot = 1
        local customButtons = {}

        local editor = Instance.new("TextBox")
        editor.Name = "ColorHex"
        editor.Position = UDim2.fromOffset(12, P.y)
        editor.Size = UDim2.new(1, -24, 0, 36)
        editor.BackgroundColor3 = menuStyle.row
        editor.TextColor3 = WHITE
        editor.Font = Enum.Font.Code
        editor.TextSize = 16
        editor.ClearTextOnFocus = false
        editor.PlaceholderText = "#RRGGBB, например #00FFFF"
        editor.ZIndex = 12
        editor.Parent = P.frame
        round(editor, UDim.new(0, 6))
        P.y += 42

        local function refreshPalette()
            local color = readColor()

            if not editor:IsFocused() then
                editor.Text = "#" .. colorHex(color)
            end

            -- Цвет рамки показывает выбранный текущий цвет.
            editor.BorderSizePixel = 2
            editor.BorderColor3 = color

            for index, button in ipairs(customButtons) do
                button.BackgroundColor3 =
                    unpackColor(cfg["CustomColor" .. index])

                button.Text = index == selectedSlot
                    and ("✓ " .. index)
                    or tostring(index)
            end
        end

        local function applyColor(color)
            cfg[prefix .. "R"] = math.floor(color.R * 255 + 0.5)
            cfg[prefix .. "G"] = math.floor(color.G * 255 + 0.5)
            cfg[prefix .. "B"] = math.floor(color.B * 255 + 0.5)
            saveCfg()
            refreshPalette()
        end

        local function addRow(colors, custom)
            local count = #colors

            for index, value in ipairs(colors) do
                local button = Instance.new("TextButton")
                button.Name = "PaletteColor"
                button.Position = UDim2.new(
                    (index - 1) / count,
                    12,
                    0,
                    P.y
                )
                button.Size = UDim2.new(1 / count, -24, 0, 32)
                button.BackgroundColor3 = unpackColor(value)
                button.BorderSizePixel = 0
                button.Text = custom and tostring(index) or ""
                button.TextColor3 = WHITE
                button.TextStrokeColor3 = Color3.new(0, 0, 0)
                button.TextStrokeTransparency = 0
                button.Font = Enum.Font.GothamBold
                button.TextSize = 15
                button.ZIndex = 12
                button.Parent = P.frame
                round(button, UDim.new(0, 5))

                if custom then
                    customButtons[index] = button
                end

                onTap(button, function()
                    if custom then
                        selectedSlot = index
                        applyColor(unpackColor(
                            cfg["CustomColor" .. index]
                        ))
                    else
                        applyColor(unpackColor(value))
                    end
                end)
            end

            P.y += 38
        end

        addRow({
            0xFFFFFF, 0xFF4545, 0xFFAA00, 0xFFFF55,
        }, false)

        addRow({
            0x55FF88, 0x00FFFF, 0x4488FF, 0xBB66FF,
        }, false)

        P.action("Применить HEX",
            "Введи шесть символов HEX в поле выше. Например FF7096. Знак # необязателен.",
            function()
                local value = editor.Text
                    :gsub("%s+", "")
                    :gsub("^#", "")

                if #value ~= 6 or not value:match("^%x+$") then
                    editor.Text = "#" .. colorHex(readColor())
                    editor.PlaceholderText = "Нужен формат #RRGGBB"
                    return
                end

                applyColor(unpackColor(tonumber(value, 16)))
            end)

        P.header("Свои цвета: нажми слот для выбора")

        addRow({
            cfg.CustomColor1,
            cfg.CustomColor2,
            cfg.CustomColor3,
            cfg.CustomColor4,
        }, true)

        P.action("Сохранить текущий цвет в выбранный слот",
            "Перезаписывает выбранный слот 1–4. Пользовательские цвета общие для всех палитр и сохраняются в конфиге.",
            function()
                cfg["CustomColor" .. selectedSlot] =
                    tonumber(colorHex(readColor()), 16)

                saveCfg()
                refreshPalette()
            end)

        table.insert(refreshers, refreshPalette)
        refreshPalette()
    end

    function P.finish()
        sf.CanvasSize = UDim2.fromOffset(0, P.y + 8)
    end

    return P
end

local function resetS1() stick1.reset() end
local function resetS2() stick2.reset() end

---------------- верх панели
local editBtn = menuStyle.switch(panel, "Перемещение", 32, 32)
menuStyle.setSwitch(editBtn, false)
makeHelp(panel, HELP_X, 36, "Перемещение",
    "Режим расстановки. Пока он включён, джойстики и кнопки не двигают персонажа, а перетаскиваются пальцем по экрану. Всё подсвечивается синим, даже если прозрачность 0%. Положение сохраняется само. Нажатие на кнопку в этом режиме выбирает её для настройки размера.")

---------------- вкладки
local TAB_W = (PANEL_W - 24 - 3 * 4) / 4
local tabs = {}
local function makeTab(i, text, name)
    local b = Instance.new("TextButton")
    b.Position = UDim2.fromOffset(12 + (i - 1) * (TAB_W + 4), 70)
    b.Size = UDim2.fromOffset(TAB_W, 28)
    b.BackgroundColor3 = menuStyle.row
    b.BorderSizePixel = 0
    b.Text = text
    b.TextColor3 = menuStyle.text
    b.Font = Enum.Font.GothamBold
    b.TextSize = 11
    b.AutoButtonColor = true
    b.ZIndex = 11
    b.Parent = panel
    round(b, UDim.new(0, 6))
    tabs[name] = b
    return b
end
makeTab(1, "Джостики", "joy")
makeTab(2, "Кнопки", "btn")
makeTab(3, "Полезное", "ray")
makeTab(4, "Опт", "opt")

local pages = {}

---------------- страница «Джостики»
local dirsBtn, color2Btn
do
    local P = newPage()
    pages.joy = P
    P.header("Джойстик 1")

    P.toggle("Джойстик 1 включён",
        "Показывает или прячет обычный круглый джойстик. Когда выключен, он не реагирует на касания. Можно держать включёнными оба джойстика сразу.",
        "On", resetS1)

    P.slider("Размер",
        "Диаметр основания джойстика. Большой джойстик точнее, но занимает больше места на экране.",
        90, 300,
        function() return cfg.Size end,
        function(v) cfg.Size = math.floor(v + 0.5); applyLayout() end, px)

    P.slider("Прозрачность",
        "Насколько виден джойстик. 0% — невидим, но продолжает работать. В режиме «Перемещение» он всё равно подсвечивается.",
        0, 1,
        function() return cfg.Opacity end,
        function(v) cfg.Opacity = r2(v); applyVisual() end, pct)

    P.slider("Мёртвая зона",
        "Область у нейтрали, где движение не считается. Убирает дрожание пальца. Для точных сетов подойдёт 2–6%.",
        0, 0.3,
        function() return cfg.Deadzone end,
        function(v) cfg.Deadzone = r2(v) end, pct)

    P.toggle("Направление по касанию",
        "Нажми в любое место круга, и персонаж сразу идёт в ту сторону, где ты коснулся относительно центра. Тянуть от центра не нужно. Нейтраль всегда в центре круга, поэтому «Центр под палец» и «Центр следует» при этом не работают. Касание в самом центре (мёртвая зона) — стоишь.",
        "TapDir", resetS1)

    P.toggle("Центр под палец",
        "Точка, куда ты положил палец, становится нейтралью. Не нужно попадать в центр круга: любой сдвиг от места касания даёт направление. Не работает, пока включено «Направление по касанию».",
        "Adaptive")

    P.toggle("Центр следует",
        "Если палец ушёл дальше края круга, нейтраль подтягивается за ним. Так лёгкий сдвиг влево или вправо всегда даёт одинаково чуткий угол. Не работает, пока включено «Направление по касанию».",
        "Follow")

    P.header("Джойстик 2 — поведение")

    P.toggle("Джойстик 2 включён",
        "Включает круг с буквами W A S D и диагоналями. По умолчанию выключен. Включи и нажми «Перемещение», чтобы поставить его на удобное место.",
        "S2_On", resetS2)

    P.slider("Размер",
        "Диаметр круга. Чем больше, тем шире каждый сектор и тем легче попасть в нужное направление.",
        100, 340,
        function() return cfg.S2_Size end,
        function(v) cfg.S2_Size = math.floor(v + 0.5); applyLayout() end, px)

    P.slider("Мёртвая зона",
        "Радиус в центре, внутри которого направление не выбирается. Касание в центре — стоишь.",
        0, 0.5,
        function() return cfg.S2_Deadzone end,
        function(v) cfg.S2_Deadzone = r2(v) end, pct)

    P.toggle("Направление по касанию",
        "Нажми на букву (или рядом с ней), и персонаж сразу идёт в это направление. Тянуть от центра не нужно: направление определяется тем, где относительно центра ты коснулся. Нейтраль всегда в центре, поэтому «Центр под палец» и «Центр следует» при этом не работают. Включено по умолчанию.",
        "S2_TapDir", resetS2)

    P.toggle("Привязка к направлениям",
        "Движение идёт строго по центру выбранного сектора. Если палец чуть дрожит внутри сектора, направление не плывёт. Выключи, чтобы угол был свободным и точным, а подсвечивалась ближайшая буква.",
        "S2_Snap", resetS2)

    dirsBtn = P.action("Направлений: 8",
        "Переключает между 8 направлениями (W, A, S, D и 4 диагонали) и 4 направлениями (только W, A, S, D). В режиме 4 диагонали исчезают вместе с буквами.",
        function()
            cfg.S2_Dirs = (cfg.S2_Dirs == 8) and 4 or 8
            stick2.reset()
            applyLayout()
            refreshToggles()
            saveCfg()
        end)

    P.slider("Залипание сектора",
        "Запас в градусах на границе секторов. Пока палец не зашёл за границу на это значение, прежний сектор остаётся. Убирает дёргание между W и W+D при скольжении пальца. 0 — выключено, 3–8° — комфортно.",
        0, 20,
        function() return cfg.S2_Hys end,
        function(v) cfg.S2_Hys = math.floor(v + 0.5) end,
        function(v) return int(v) .. "°" end)

    P.toggle("Центр под палец",
        "Нейтраль там, куда лёг палец. Работает только если «Направление по касанию» выключено.",
        "S2_Adaptive")

    P.toggle("Центр следует",
        "Если палец ушёл за край круга, нейтраль подтягивается за ним. Работает только если «Направление по касанию» выключено.",
        "S2_Follow")

    P.header("Вид 2 — круг")

    P.slider("Прозрачность",
        "Видимость заливки круга. 0% — круг невидим, но работает.",
        0, 1,
        function() return cfg.S2_Opacity end,
        function(v) cfg.S2_Opacity = r2(v); applyVisual() end, pct)

    P.slider("Скругление",
        "Форма: от квадрата (0%) до идеального круга (100%).",
        0, 0.5,
        function() return cfg.S2_Round end,
        function(v) cfg.S2_Round = r2(v); applyLayout() end,
        function(v) return pct(v * 2) end)

    P.toggle("Обводка",
        "Белая рамка вокруг круга. Помогает видеть границу, когда заливка почти прозрачная.",
        "S2_Stroke")

    P.slider("Толщина обводки",
        "Толщина рамки в пикселях.",
        1, 6,
        function() return cfg.S2_StrokeW end,
        function(v) cfg.S2_StrokeW = math.floor(v + 0.5); applyVisual() end, px)

    P.toggle("Разделители",
        "Тонкие линии между секторами. По умолчанию выключены, чтобы круг был чистым.",
        "S2_Lines")

    P.header("Буквы")

    P.toggle("Буквы",
        "Подписи направлений: W, A, S, D и диагонали. Без фона, только текст. Активная буква подсвечивается цветом.",
        "S2_Letters")

    P.slider("Размер основных (WASD)",
        "Размер букв W, A, S, D относительно круга.",
        0.12, 0.4,
        function() return cfg.S2_LetterSize end,
        function(v) cfg.S2_LetterSize = r2(v); applyLayout() end, pct)

    P.slider("Размер диагоналей",
        "Размер букв W+A, W+D, S+A, S+D относительно основных. 100% — одинаковые, меньше — диагонали мельче.",
        0.3, 1,
        function() return cfg.S2_DiagScale end,
        function(v) cfg.S2_DiagScale = r2(v); applyLayout() end, pct)

    P.slider("Дальность букв",
        "Как далеко от центра стоят буквы. Больше — ближе к краю, меньше — ближе к центру.",
        0.45, 0.95,
        function() return cfg.S2_LetterDist end,
        function(v) cfg.S2_LetterDist = r2(v); applyLayout() end, pct)

    P.slider("Прозрачность букв",
        "Видимость текста неактивных букв. Активная буква всегда видна полностью.",
        0, 1,
        function() return cfg.S2_LetterOp end,
        function(v) cfg.S2_LetterOp = r2(v); applyVisual() end, pct)

    color2Btn = P.action("Цвет активной буквы",
        "Цвет буквы, в чьём секторе сейчас палец. Нажимай, чтобы листать 6 вариантов: синий, зелёный, красный, белый, фиолетовый, жёлтый.",
        function()
            cfg.S2_Color = cfg.S2_Color % #PRESS_COLORS + 1
            refreshToggles()
            applyVisual()
            saveCfg()
        end)

    P.header("Точка в центре")

    P.toggle("Точка",
        "Круглая точка в центре джойстика. Работает в обоих режимах — и в первом, и во втором. Едет за пальцем. Можно спрятать, если хватает подсветки буквы.",
        "PointOn")

    P.slider("Размер точки",
        "Диаметр точки относительно круга. 42% — как в первом джойстике.",
        0.1, 0.7,
        function() return cfg.S2_Knob end,
        function(v) cfg.S2_Knob = r2(v); applyLayout() end, pct)

    P.toggle("Точка в сектор",
        "Точка прыгает в центр выбранного сектора вместо того, чтобы точно следовать за пальцем.",
        "S2_KnobSnap")

    P.finish()
end

---------------- страница «Кнопки»
local gridCells, modeBtn, allBtn, colorBtn
local refreshScale
do
    local P = newPage()
    pages.btn = P
    local sf = P.frame

    P.slider("Размер кнопок",
        "Общий размер всех кнопок направлений. Размер отдельной кнопки можно изменить ниже.",
        30, 140,
        function() return cfg.BtnSize end,
        function(v) cfg.BtnSize = math.floor(v + 0.5); applyLayout() end, px)

    P.slider("Прозрачность кнопок",
        "Видимость кнопок. 0% — невидимы, но работают. Не зависит от прозрачности джойстиков.",
        0, 1,
        function() return cfg.BtnOpacity end,
        function(v) cfg.BtnOpacity = r2(v); applyVisual() end, pct)

    P.slider("Скругление",
        "Форма кнопок: от квадрата (0%) до круга (100%).",
        0, 0.5,
        function() return cfg.BtnRound end,
        function(v) cfg.BtnRound = r2(v); applyLayout() end,
        function(v) return pct(v * 2) end)

    P.toggle("Подписи",
        "Буквы на кнопках (W, W+A и т. д.). Выключи для чистого вида, если ты и так знаешь раскладку.",
        "BtnLabels")

    P.toggle("Обводка",
        "Рамка вокруг каждой кнопки.",
        "BtnStroke")

    P.toggle("Залипание",
        "Тап включает кнопку, повторный тап выключает. Не нужно держать палец. Две кнопки можно включить вместе, они сложатся в диагональ.",
        "BtnLatch", clearButtons)

    colorBtn = P.action("Цвет нажатия",
        "Цвет кнопки, пока она нажата. Листает 6 вариантов.",
        function()
            cfg.BtnColor = cfg.BtnColor % #PRESS_COLORS + 1
            refreshToggles()
            applyVisual()
            saveCfg()
        end)

    -- сетка выбора
    local gl = label(sf, "Сетка кнопок", P.y + 2, 16)
    gl.Size = UDim2.new(1, -50, 0, 16)
    makeHelp(sf, HELP_X, P.y - 2, "Сетка кнопок",
        "Каждая клетка — одна кнопка. В режиме ПОКАЗ тап по клетке включает или выключает кнопку на экране. В режиме ВЫБОР тап выбирает кнопку, и ползунок «Размер выбранной» внизу меняет только её. Центральная клетка переключает режим.")
    P.y += 24

    local GRID_Y = P.y
    gridCells = {}
    local function gridBtn(c, r, text)
        local b = Instance.new("TextButton")
        b.Position = UDim2.fromOffset(12 + c * 93, GRID_Y + r * 28)
        b.Size = UDim2.fromOffset(90, 25)
        b.BackgroundColor3 = menuStyle.row
        b.BorderSizePixel = 0
        b.Text = text
        b.TextColor3 = WHITE
        b.Font = Enum.Font.GothamBold
        b.TextSize = 12
        b.AutoButtonColor = true
        b.ZIndex = 11
        b.Parent = sf
        round(b, UDim.new(0, 6))
        return b
    end

    for _, k in ipairs(KEYS) do
        local b = gridBtn(k.c, k.r, k.text)
        gridCells[k.id] = b
        onTap(b, function()
            if selectMode then
                selId = k.id
                onSelect()
            else
                cfg[K(k.id, "On")] = 1 - cfg[K(k.id, "On")]
                pressed[k.id] = nil
                applyLayout()
                refreshToggles()
                saveCfg()
            end
        end)
    end
    modeBtn = gridBtn(1, 1, "")
    onTap(modeBtn, function()
        selectMode = not selectMode
        refreshToggles()
        applyVisual()
    end)
    P.y += 90

    allBtn = P.action("Показать все кнопки",
        "Включает все 8 кнопок разом. Если все уже видны, прячет их все.",
        function()
            local all = true
            for _, k in ipairs(KEYS) do
                if cfg[K(k.id, "On")] ~= 1 then all = false end
            end
            for _, k in ipairs(KEYS) do
                cfg[K(k.id, "On")] = all and 0 or 1
            end
            pressed = {}
            applyLayout()
            refreshToggles()
            saveCfg()
        end)

    refreshScale = P.slider("Размер выбранной",
        "Индивидуальный размер той кнопки, которая выбрана (режим ВЫБОР в сетке или касание кнопки в режиме «Перемещение»). От 0.4× до 2.5× от общего размера.",
        0.4, 2.5,
        function() return cfg[K(selId, "Scale")] end,
        function(v) cfg[K(selId, "Scale")] = math.floor(v * 20 + 0.5) / 20; applyLayout() end,
        function(v) return string.format("%.2fx", v) end,
        function() return "Размер выбранной (" .. btns[selId].key.text .. ")" end)

    P.finish()
end

---------------- страница «Полезное»
do
    local P = newPage()
    pages.ray = P

        local function featureToggle(title, help, key, set)
        local configKeys = {
            jump = "DirectionalJumpOn",
            lines = "PlayerLinesOn",
        }

        local button
        button = P.switch(title, help, function()
            extras[set](not extras[key])
            menuStyle.setSwitch(button, extras[key])

            local configKey = configKeys[key]
            if configKey then
                cfg[configKey] = extras[key] and 1 or 0
                saveCfg()
            end
        end)

        menuStyle.setSwitch(button, extras[key])
    end


    featureToggle("Directional Jump",
        "При запросе прыжка через 0,03 с разворачивает персонажа по горизонтальному направлению камеры. При выключении возвращает автоповорот.",
        "jump", "setJump")
    featureToggle("Player Lines",
        "Разноцветные линии из головы игроков другой команды в направлении их взгляда. Игроки с той же командой не отображаются.",
        "lines", "setLines")

    local distanceRow = menuStyle.card(P.frame, P.y, 38)
    local distanceLabel = label(distanceRow, "Line Dist", 0, 38)
    distanceLabel.Position = UDim2.fromOffset(10, 0)
    distanceLabel.Size = UDim2.fromOffset(105, 38)
    distanceLabel.Font = Enum.Font.Gotham
    distanceLabel.TextColor3 = menuStyle.text
    distanceLabel.ZIndex = 12
    local distanceValue = label(distanceRow, tostring(extras.distance), 0, 38, Enum.TextXAlignment.Center)
    distanceValue.Position = UDim2.new(1, -81, 0, 0)
    distanceValue.Size = UDim2.fromOffset(40, 38)
    distanceValue.ZIndex = 12
    local function distanceButton(text, right, step)
        local button = rowButton(distanceRow, text, 7, 24)
        button.Position = UDim2.new(1, right, 0, 7)
        button.Size = UDim2.fromOffset(24, 24)
        button.BackgroundColor3 = menuStyle.edge
        button.Font = Enum.Font.GothamBold
        button.ZIndex = 12
        onTap(button, function()
                        extras.distance = math.clamp(extras.distance + step, 0, 100)
            cfg.PlayerLinesDistance = extras.distance
            distanceValue.Text = tostring(extras.distance)
            saveCfg()

        end)
    end
    distanceButton("−", -108, -10)
    distanceButton("+", -38, 10)
    P.y += 44
    P.header("Хитбоксы мяча")

    P.toggle("Хитбоксы включены",
        "Изменяет существующий BoundingBox у мячей с тегом Ball. Выключение восстанавливает исходный размер.",
        "HitboxOn")

    P.slider("Размер хитбокса",
        "Полный размер по каждой оси в studs. 6 означает 6 × 6 × 6, не радиус.",
        1, 20,
        function() return cfg.HitboxSize end,
        function(v)
            cfg.HitboxSize = math.floor(v * 10 + 0.5) / 10
        end,
        f1)

    P.slider("Прозрачность заливки",
        "1 — заливки нет; 0 — непрозрачная сфера.",
        0, 1,
        function() return cfg.HitboxFillTransparency end,
        function(v)
            cfg.HitboxFillTransparency =
                math.floor(v * 100 + 0.5) / 100
        end,
        f2)

    P.palette("Цвет заливки", "Hitbox")
    
    P.toggle("RGB-переливание заливки",
        "Плавно меняет оттенок заливки у всех мячей. При выключении возвращается выбранный цвет RGB.",
        "HitboxRainbowOn")

    P.slider("Время полного переливания",
        "Сколько секунд занимает полный цикл цветов. Меньше — быстрее.",
        2, 30,
        function() return cfg.HitboxRainbowPeriod end,
        function(v)
            cfg.HitboxRainbowPeriod = math.floor(v * 10 + 0.5) / 10
        end,
        function(v) return string.format("%.1f с", v) end)

    P.slider("Насыщенность переливания",
        "0 — белый; 1 — насыщенные цвета.",
        0, 1,
        function() return cfg.HitboxRainbowSaturation end,
        function(v)
            cfg.HitboxRainbowSaturation =
                math.floor(v * 100 + 0.5) / 100
        end,
        f2)

    P.slider("Яркость переливания",
        "Яркость цвета HSV. Это не источник света и не настройка прозрачности.",
        0, 1,
        function() return cfg.HitboxRainbowBrightness end,
        function(v)
            cfg.HitboxRainbowBrightness =
                math.floor(v * 100 + 0.5) / 100
        end,
        f2)
    
        P.toggle("Переливание между выбранными цветами",
        "При включённом RGB-переливании использует цикл 1 → 2 → 3 → 1 вместо полной радуги.",
        "HitboxCustomCycle")

    P.palette("Переливание: цвет 1", "Cycle1")
    P.palette("Переливание: цвет 2", "Cycle2")
    P.palette("Переливание: цвет 3", "Cycle3")
    P.header("Ball Predict")

    P.toggle("Предикт линии",
        "Рисует в мире линию вперёд от персонажа, пока он в прыжке. Направление берётся из того, куда ты сейчас ведёшь джойстик или жмёшь кнопки, так видно, куда полетит сет.",
        "PredictOn")

    P.slider("Длина луча",
        "Длина линии в стадах (studs).",
        10, 250,
        function() return cfg.RayLength end,
        function(v) cfg.RayLength = math.floor(v + 0.5) end,
        function(v) return tostring(v) .. " st" end)

    P.slider("Толщина линии",
        "Ширина линии луча.",
        0.05, 1,
        function() return cfg.LineWidth end,
        function(v) cfg.LineWidth = r2(v) end, f2)

    P.slider("Размер точки",
        "Диаметр круглой метки в конце луча.",
        0.5, 5,
        function() return cfg.MarkerSize end,
        function(v) cfg.MarkerSize = math.floor(v * 10 + 0.5) / 10 end, f1)

    P.slider("Цвет R",
        "Красная составляющая цвета луча (0–255).",
        0, 255,
        function() return cfg.ColorR end,
        function(v) cfg.ColorR = math.floor(v + 0.5) end, int)

    P.slider("Цвет G",
        "Зелёная составляющая цвета луча (0–255).",
        0, 255,
        function() return cfg.ColorG end,
        function(v) cfg.ColorG = math.floor(v + 0.5) end, int)

    P.slider("Цвет B",
        "Синяя составляющая цвета луча (0–255).",
        0, 255,
        function() return cfg.ColorB end,
        function(v) cfg.ColorB = math.floor(v + 0.5) end, int)
        
        P.finish()
end

---------------- страница «Оптимизация»
do
    local P = newPage()
    pages.opt = P
    
    P.header("Оформление мира")

    P.toggle("Grey Sky",
        "Серая атмосферная дымка и затемнение мира. Не заменяет текстуру неба. Выключение возвращает исходную атмосферу.",
        "GreySkyOn")

    P.toggle("Отключить тени",
        "Отключает глобальные тени и CastShadow у деталей. При выключении восстанавливает сохранённые значения.",
        "NoShadowsOn")

    P.slider("Насыщенность",
        "−1 — чёрно-белое изображение; 0 — без дополнительной коррекции; 1 — повышенная насыщенность.",
        -1, 1,
        function() return cfg.WorldSaturation end,
        function(v)
            cfg.WorldSaturation = math.floor(v * 100 + 0.5) / 100
        end,
        f2)
       
            P.header("Цвет мира")

    P.toggle("Цветовой фильтр мира",
        "Тонирует изображение через ColorCorrectionEffect. Не перекрашивает детали. Белый RGB 255/255/255 — нейтральный.",
        "WorldTintOn")

        P.palette("Цвет мира", "WorldTint")

          
        P.header("FPS и память")

    P.toggle("Повышенный лимит FPS",
        "Работает независимо от оптимизации. Требует поддержки setfpscap исполнителем. Высокий лимит увеличивает нагрев.",
        "OptFpsOn",
        function()
            OPTAPI.fps()
        end)

    P.slider("Лимит FPS",
        "Целевой предел кадров. Достижимый FPS зависит от телефона, температуры и игры.",
        30, 240,
        function() return cfg.OptFps end,
        function(v)
            cfg.OptFps = math.clamp(
                math.floor(v / 5 + 0.5) * 5,
                30,
                240
            )
            OPTAPI.fps()
        end,
        function(v)
            return tostring(v) .. " FPS"
        end)

    do
        local memoryButton

        memoryButton = P.action("Очистить Lua-память",
            "Разовая попытка сборки недостижимых Lua-объектов. Не удаляет ресурсы игры. Может быть недоступна в исполнителе и вызвать краткую паузу.",
            function()
                local ok, message = OPTAPI.now()

                memoryButton.Text = message
                    or (ok and "Запрос выполнен" or "Недоступно")

                task.delay(5, function()
                    if memoryButton.Parent then
                        memoryButton.Text = "Очистить Lua-память"
                    end
                end)
            end)
    end

    P.finish()
end

---------------- обновление переключателей
function refreshToggles()
    for _, t in ipairs(togList) do
        menuStyle.setSwitch(t.btn, cfg[t.key] == 1)
    end

    dirsBtn.Text = "Направлений: " .. cfg.S2_Dirs
    dirsBtn.BackgroundColor3 = ON

    local c2 = pressColor(cfg.S2_Color)
    color2Btn.BackgroundColor3 = c2
    color2Btn.TextColor3 = (c2 == WHITE) and DARK or WHITE

    local cb = pressColor(cfg.BtnColor)
    colorBtn.BackgroundColor3 = cb
    colorBtn.TextColor3 = (cb == WHITE) and DARK or WHITE

    local all = true
    for _, k in ipairs(KEYS) do
        local on = cfg[K(k.id, "On")] == 1
        if not on then all = false end
        local cell = gridCells[k.id]
        if selectMode then
            cell.BackgroundColor3 = (k.id == selId) and Color3.fromRGB(200, 150, 0) or menuStyle.row
        else
            cell.BackgroundColor3 = on and ON or menuStyle.row
        end
    end
    modeBtn.Text = selectMode and "ВЫБОР ⇄" or "ПОКАЗ ⇄"
    modeBtn.BackgroundColor3 = selectMode and Color3.fromRGB(200, 150, 0) or Color3.fromRGB(80, 80, 80)
    allBtn.Text = all and "Скрыть все кнопки" or "Показать все кнопки"
    allBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
end
refreshToggles()

onSelect = function()
    refreshScale()
    refreshToggles()
    applyVisual()
end

---------------- вкладки: переключение
local function showTab(name)
    hideHelp()
    for n, pg in pairs(pages) do
        pg.frame.Visible = (n == name)
    end
    for n, b in pairs(tabs) do
        b.BackgroundColor3 = (n == name) and menuStyle.edge or menuStyle.row
        b.TextColor3 = (n == name) and menuStyle.on or menuStyle.text
    end
end
showTab("joy")
for n, b in pairs(tabs) do
    onTap(b, function() showTab(n) end)
end

---------------- нижние кнопки
local function bottomButton(text, x, y, w)
    local b = Instance.new("TextButton")
    b.Position = UDim2.fromOffset(x, y)
    b.Size = UDim2.fromOffset(w, 34)
    b.BackgroundColor3 = menuStyle.row
    b.BackgroundTransparency = 0.1
    b.BorderSizePixel = 0
    b.Text = text
    b.TextColor3 = menuStyle.text
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.AutoButtonColor = true
    b.ZIndex = 11
    b.Parent = panel
    round(b, UDim.new(0, 6))
    return b
end

local resetBtn = bottomButton("Сбросить", 12, 372, 112)
makeHelp(panel, UDim2.fromOffset(128, 0), 378, "Сбросить",
    "Возвращает ВСЕ настройки, позиции и размеры к значениям по умолчанию. Джойстик 2 при этом снова выключается. Отменить нельзя.")
local closeBtn = bottomButton("Закрыть", 160, 372, 128)

local killBtn = bottomButton("KILL SCRIPT", 12, 414, PANEL_W - 24 - 38)
killBtn.BackgroundColor3 = Color3.fromRGB(140, 20, 20)
makeHelp(panel, HELP_X, 420, "KILL SCRIPT",
    "Полностью выключает скрипт: убирает джойстики, кнопки, меню и луч, возвращает стоковое управление Роблокса. Чтобы запустить снова, выполни скрипт заново.")

local function setEdit(on)
    editMode = on
    stick1.reset()
    stick2.reset()
    clearButtons()
    menuStyle.switches[editBtn].caption.Text = on and "Перемещение (тяни элементы)" or "Перемещение"
    menuStyle.setSwitch(editBtn, on)
    applyVisual()
end

onTap(editBtn, function() setEdit(not editMode) end)

onTap(resetBtn, function()
    for k, v in pairs(DEFAULT) do cfg[k] = v end
    gear.Position = UDim2.fromScale(cfg.GearX, cfg.GearY)
    panel.Position = UDim2.fromScale(cfg.PanelX, cfg.PanelY)
    pressed = {}
    stick1.reset()
    stick2.reset()
    applyLayout()
    for _, r in ipairs(refreshers) do r() end
    refreshToggles()
    saveCfg()
    OPTAPI.refresh()
end)

local function closePanel()
    hideHelp()
    panel.Visible = false
    selectMode = false
    setEdit(false)
    refreshToggles()
    saveCfg()
end

onTap(closeBtn, closePanel)
table.insert(conns, gear.Activated:Connect(function()
    if gearMoved then return end
    if panel.Visible then closePanel() else panel.Visible = true end
end))

table.insert(conns, gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
    applyLayout()
    fitPanel()
end))

---------------------------------------------------------------- BALL PREDICT (луч направления в прыжке)
local linePart = Instance.new("Part")
linePart.Name = "BPPredictLine"
linePart.Anchored = true
linePart.CanCollide = false
linePart.CanQuery = false
linePart.CanTouch = false
linePart.Massless = true
linePart.CastShadow = false
linePart.Material = Enum.Material.Neon
linePart.Transparency = 1
linePart.Parent = WS.CurrentCamera

local circleMarker = Instance.new("Part")
circleMarker.Name = "BPPredictMarker"
circleMarker.Shape = Enum.PartType.Cylinder
circleMarker.Anchored = true
circleMarker.CanCollide = false
circleMarker.CanQuery = false
circleMarker.CanTouch = false
circleMarker.Massless = true
circleMarker.CastShadow = false
circleMarker.Material = Enum.Material.Neon
circleMarker.Transparency = 1
circleMarker.Parent = WS.CurrentCamera

local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Exclude
local rayDown = Vector3.new(0, -50, 0)
local rot90 = CFrame.Angles(0, 0, math.rad(90))

local function hideRay()
    linePart.Transparency = 1
    circleMarker.Transparency = 1
end

local rConn = RunService.RenderStepped:Connect(function()
    if cfg.PredictOn == 0 then return hideRay() end

    local cam = WS.CurrentCamera
    local char = lp.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not (cam and hum and root) then return hideRay() end

    local state = hum:GetState()
    if state ~= Enum.HumanoidStateType.Freefall and state ~= Enum.HumanoidStateType.Jumping then
        return hideRay()
    end

    if linePart.Parent ~= cam then
        linePart.Parent = cam
        circleMarker.Parent = cam
    end

    rayParams.FilterDescendantsInstances = { char, cam }
    local hit = WS:Raycast(root.Position, rayDown, rayParams)
    local floorY = hit and hit.Position.Y or (root.Position.Y - 2.5)

    local look = Vector3.new(root.CFrame.LookVector.X, 0, root.CFrame.LookVector.Z)
    local dir = look.Magnitude > 0.01 and look.Unit or Vector3.new(0, 0, -1)

    if curMove.Magnitude > 0.1 then
        local cl = Vector3.new(cam.CFrame.LookVector.X, 0, cam.CFrame.LookVector.Z)
        local cr = Vector3.new(cam.CFrame.RightVector.X, 0, cam.CFrame.RightVector.Z)
        if cl.Magnitude > 0.01 then
            local d = cl.Unit * (-curMove.Y) + cr * curMove.X
            if d.Magnitude > 0.01 then dir = d.Unit end
        end
    end

    local startPos = Vector3.new(root.Position.X, floorY + 0.1, root.Position.Z)
    local endPos = startPos + dir * cfg.RayLength
    local centerPos = startPos + dir * (cfg.RayLength / 2)
    local color = Color3.fromRGB(cfg.ColorR, cfg.ColorG, cfg.ColorB)

    linePart.Size = Vector3.new(cfg.LineWidth, 0.1, cfg.RayLength)
    linePart.CFrame = CFrame.lookAt(centerPos, endPos)
    linePart.Color = color
    linePart.Transparency = 0.3

    circleMarker.Size = Vector3.new(0.1, cfg.MarkerSize, cfg.MarkerSize)
    circleMarker.CFrame = CFrame.new(endPos) * rot90
    circleMarker.Color = color
    circleMarker.Transparency = 0.3
end)

---------------------------------------------------------------- DIRECTIONAL JUMP + PLAYER LINES
-- DIRECTIONAL JUMP + PLAYER LINES: begin runtime
do
    local jumpGeneration = 0
    local jumpHumanoid

    local function currentHumanoid()
        local character = lp.Character
        return character and character:FindFirstChildOfClass("Humanoid")
    end

    local function restoreJump()
        if jumpHumanoid and jumpHumanoid.Parent then
            jumpHumanoid.AutoRotate = true
        end
        jumpHumanoid = nil
    end

    function extras.setJump(enabled)
        extras.jump = enabled
        jumpGeneration = jumpGeneration + 1
        if not enabled then
            restoreJump()
            local humanoid = currentHumanoid()
            if humanoid then humanoid.AutoRotate = true end
        end
    end

    table.insert(conns, lp.CharacterRemoving:Connect(function(character)
        if jumpHumanoid and jumpHumanoid.Parent == character then restoreJump() end
    end))
    table.insert(conns, UIS.JumpRequest:Connect(function()
        local character = lp.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if extras.jump and humanoid and root then
            local generation = jumpGeneration
            task.defer(function()
                task.wait(0.03)
                if not alive or not extras.jump or generation ~= jumpGeneration
                    or lp.Character ~= character or humanoid.Parent ~= character or root.Parent ~= character then
                    return
                end
                local camera = WS.CurrentCamera
                if not camera then return end
                local look = camera.CFrame.LookVector
                local dir = Vector3.new(look.X, 0, look.Z)
                if dir.Magnitude > 0 then
                    root.CFrame = CFrame.lookAt(root.Position, root.Position + dir.Unit)
                    humanoid.AutoRotate = false
                    jumpHumanoid = humanoid
                end
            end)
        end
    end))

    local lines = {}
    local owned = {}
    local lineColors = {
        Color3.fromRGB(255, 0, 0), Color3.fromRGB(0, 255, 0),
        Color3.fromRGB(0, 0, 255), Color3.fromRGB(255, 165, 0),
        Color3.fromRGB(128, 0, 128), Color3.fromRGB(255, 255, 0),
        Color3.fromRGB(139, 0, 0), Color3.fromRGB(0, 100, 0),
    }

    function extras.owns(object)
        return owned[object] == true
    end

    local function removeLine(player)
        local data = lines[player]
        if not data then return end
        pcall(function() data.beam:Destroy() end)
        pcall(function() data.target:Destroy() end)
        pcall(function() data.attachment:Destroy() end)
        owned[data.beam] = nil
        owned[data.target] = nil
        lines[player] = nil
    end

    function extras.setLines(enabled)
        extras.lines = enabled
        if not enabled then
            for player in pairs(lines) do removeLine(player) end
        end
    end

    local function updateLine(player, index)
        if player == lp or player.Team == lp.Team then removeLine(player) return end
        local character = player.Character
        local head = character and character:FindFirstChild("Head")
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if not head or not root then removeLine(player) return end

        local data = lines[player]
        if data and (data.attachment.Parent ~= head or data.beam.Parent ~= head or data.target.Parent ~= WS) then
            removeLine(player)
            data = nil
        end

        local endpoint = head.Position + root.CFrame.LookVector * extras.distance
        if not data then
            local attachment = Instance.new("Attachment")
            attachment.Parent = head
            local target = Instance.new("Part")
            target.Name = "MeitneriumLineTarget"
            target.Anchored = true
            target.CanCollide = false
            target.CanQuery = false
            target.CanTouch = false
            target.Transparency = 1
            target.Size = Vector3.new(0.1, 0.1, 0.1)
            target.Position = endpoint
            owned[target] = true
            target.Parent = WS
            local targetAttachment = Instance.new("Attachment")
            targetAttachment.Parent = target
            local beam = Instance.new("Beam")
            beam.Attachment0 = attachment
            beam.Attachment1 = targetAttachment
            beam.Width0 = 0.25
            beam.Width1 = 0.25
            beam.FaceCamera = true
            beam.LightEmission = 1
            beam.Transparency = NumberSequence.new(0.3)
            beam.Color = ColorSequence.new(lineColors[((index - 1) % #lineColors) + 1])
            owned[beam] = true
            beam.Parent = head
            lines[player] = { beam = beam, target = target, attachment = attachment }
        else
            data.target.Position = endpoint
        end
    end

    table.insert(conns, RunService.RenderStepped:Connect(function()
        if not alive or not extras.lines then return end
        for index, player in ipairs(Players:GetPlayers()) do
            updateLine(player, index)
        end
    end))
    table.insert(conns, Players.PlayerRemoving:Connect(removeLine))

    function extras.cleanup()
        extras.jump = false
        jumpGeneration = jumpGeneration + 1
        restoreJump()
        extras.setLines(false)
    end
end
-- DIRECTIONAL JUMP + PLAYER LINES: end runtime

---------------------------------------------------------------- ОБЛАСТЬ МЯЧА: ТОЛЬКО ЗАЛИВКА
do
    local CS = game:GetService("CollectionService")
    local tracked = {}
    local owned = {}
    local stopped = false
    local elapsed = 0

    local previousOwns = extras.owns
    local ownsWrapper = function(object)
        return owned[object] == true or previousOwns(object)
    end
    extras.owns = ownsWrapper

    local function bounded(value, fallback, minimum, maximum)
        if type(value) ~= "number"
            or value ~= value
            or value == math.huge
            or value == -math.huge then
            return fallback
        end

        return math.clamp(value, minimum, maximum)
    end

    local function getRoot(ball)
        if not ball:IsDescendantOf(WS) then
            return nil
        end

        if ball:IsA("BasePart") then
            return ball
        end

        if ball:IsA("Model") then
            return ball.PrimaryPart
                or ball:FindFirstChildWhichIsA("BasePart", true)
        end

        return nil
    end

    local function removeBall(ball)
        local data = tracked[ball]
        if not data then return end

        tracked[ball] = nil
        owned[data.fill] = nil
        data.fill:Destroy()
    end

    local function clear()
        while true do
            local ball = next(tracked)
            if not ball then break end
            removeBall(ball)
        end
    end

    local function update()
        if stopped then return end

        if not alive or cfg.HitboxOn ~= 1 then
            clear()
            return
        end

        local radius = bounded(cfg.HitboxSize, 6, 1, 20) * 0.5
        local transparency = bounded(
            cfg.HitboxFillTransparency, 1, 0, 1
        )
                local color

        if cfg.HitboxRainbowOn == 1 then
            local period = bounded(
                cfg.HitboxRainbowPeriod, 8, 2, 30
            )
            local saturation = bounded(
                cfg.HitboxRainbowSaturation, 1, 0, 1
            )
            local brightness = bounded(
                cfg.HitboxRainbowBrightness, 1, 0, 1
            )

            if cfg.HitboxCustomCycle == 1 then
                local function cycleColor(index)
                    local prefix = "Cycle" .. index

                    return Color3.fromRGB(
                        bounded(cfg[prefix .. "R"], 255, 0, 255),
                        bounded(cfg[prefix .. "G"], 255, 0, 255),
                        bounded(cfg[prefix .. "B"], 255, 0, 255)
                    )
                end

                local phase = (os.clock() / period) % 1
                local position = phase * 3
                local first = math.floor(position) + 1
                local second = first % 3 + 1
                local fraction = position - math.floor(position)

                color = cycleColor(first):Lerp(
                    cycleColor(second),
                    fraction
                )
            else
                color = Color3.fromHSV(
                    (os.clock() / period) % 1,
                    saturation,
                    brightness
                )
            end
        else
            color = Color3.fromRGB(
                bounded(cfg.HitboxR, 0, 0, 255),
                bounded(cfg.HitboxG, 255, 0, 255),
                bounded(cfg.HitboxB, 255, 0, 255)
            )
        end


        for ball, data in pairs(tracked) do
            if not CS:HasTag(ball, "Ball")
                or getRoot(ball) ~= data.root
                or data.fill.Parent ~= data.root then
                removeBall(ball)
            end
        end

        for _, ball in ipairs(CS:GetTagged("Ball")) do
            local root = getRoot(ball)

            if root then
                local data = tracked[ball]

                if not data then
                    local fill = Instance.new("SphereHandleAdornment")
                    fill.Name = "NyxAreaFill"
                    fill.Adornee = root
                    fill.CFrame = CFrame.identity
                    fill.AlwaysOnTop = false
                    fill.ZIndex = -1
                    fill.Visible = false

                    owned[fill] = true
                    fill.Parent = root

                    data = {
                        root = root,
                        fill = fill,
                    }
                    tracked[ball] = data
                end

                local fill = data.fill

                if fill.Radius ~= radius then
                    fill.Radius = radius
                end
                if fill.Color3 ~= color then
                    fill.Color3 = color
                end
                if fill.Transparency ~= transparency then
                    fill.Transparency = transparency
                end

                fill.Visible = transparency < 1
            end
        end
    end

    local removedConnection =
        CS:GetInstanceRemovedSignal("Ball"):Connect(removeBall)

    -- Проверяем настройки и новые мячи 5 раз в секунду.
    -- Перемещение заливки наследуется от Adornee автоматически.
    local heartbeatConnection = RunService.Heartbeat:Connect(function(dt)
        elapsed += dt

        local interval = cfg.HitboxRainbowOn == 1 and 0.05 or 0.2
        if elapsed < interval then return end
        elapsed = 0
        update()
    end)

    local previousCleanup = extras.cleanup

    function extras.cleanup()
        if not stopped then
            stopped = true
            heartbeatConnection:Disconnect()
            removedConnection:Disconnect()
            clear()

            if extras.owns == ownsWrapper then
                extras.owns = previousOwns
            end
        end

        previousCleanup()
    end

    update()
end

---------------------------------------------------------------- ОСНОВНАЯ ОЧИСТКА И КНОПКА KILL SCRIPT
local cleanupStarted = false

local function cleanup()
    if cleanupStarted then return end
    cleanupStarted = true
    alive = false

    local function safely(label, fn)
        local ok, err = pcall(fn)
        if not ok then
            warn("[Nyx cleanup / " .. label .. "] " .. tostring(err))
        end
    end

    safely("основной RenderStep", function()
        RunService:UnbindFromRenderStep("NyxJoystick")
    end)

    safely("старый RenderStep контуров", function()
        RunService:UnbindFromRenderStep("NyxHitboxContour3D")
    end)

    safely("дополнительные модули и заливка", function()
        extras.cleanup()
    end)

    safely("предикт", function()
        if rConn then
            rConn:Disconnect()
        end
    end)

    for _, connection in ipairs(conns) do
        safely("отключение события", function()
            connection:Disconnect()
        end)
    end
    table.clear(conns)

    safely("сброс джойстика 1", function()
        stick1.reset()
    end)

    safely("сброс джойстика 2", function()
        stick2.reset()
    end)

    safely("сброс кнопок", function()
        clearButtons()
    end)

    for frame in pairs(hidden) do
        safely("восстановление штатных кнопок", function()
            if frame.Parent then
                frame.Visible = true
            end
        end)
    end
    table.clear(hidden)

    safely("линия предикта", function()
        if linePart then
            linePart:Destroy()
        end
    end)

    safely("маркер предикта", function()
        if circleMarker then
            circleMarker:Destroy()
        end
    end)

    safely("восстановление FPS", function()
        OPTAPI.undoAll()
    end)

    safely("удаление интерфейса", function()
        gui:Destroy()
    end)

    if getgenv then
        local env = getgenv()
        if env.__NyxJoystickCleanup == cleanup then
            env.__NyxJoystickCleanup = nil
        end
    end
end

table.insert(conns, killBtn.Activated:Connect(cleanup))

if getgenv then
    getgenv().__NyxJoystickCleanup = cleanup
end

---------------------------------------------------------------- FPS + РУЧНАЯ СБОРКА LUA-ПАМЯТИ
do
    local stopped = false
    local fpsApplied = false
    local previousCap
    local lastAppliedCap
    local lastCollection = -math.huge
    local collectionRunning = false

    -- Считываем исходный лимит, только если исполнитель
    -- действительно предоставляет соответствующую функцию.
    if type(getfpscap) == "function" then
        local ok, value = pcall(getfpscap)

        if ok
            and type(value) == "number"
            and value == value
            and value >= 0
            and value < math.huge then
            previousCap = value
        end
    end

    local function restoreFps()
        if not fpsApplied then
            return true
        end

        if previousCap == nil then
            return false,
                "Исходный FPS-лимит неизвестен: getfpscap недоступен."
        end

        if type(setfpscap) ~= "function" then
            return false, "setfpscap недоступен."
        end

        local ok, err = pcall(setfpscap, previousCap)

        if ok then
            fpsApplied = false
            lastAppliedCap = nil
            return true
        end

        return false, tostring(err)
    end

    local function applyFps()
        if stopped then
            return false, "Модуль остановлен."
        end

        if cfg.OptFpsOn ~= 1 then
            return restoreFps()
        end

        if type(setfpscap) ~= "function" then
            return false,
                "Исполнитель не предоставляет setfpscap."
        end

        local value = cfg.OptFps

        if type(value) ~= "number"
            or value ~= value
            or value == math.huge
            or value == -math.huge then
            return false, "Некорректный лимит FPS."
        end

        value = math.clamp(math.floor(value + 0.5), 30, 240)

        -- Не вызываем API повторно с тем же значением.
        if fpsApplied and lastAppliedCap == value then
            return true
        end

        local ok, err = pcall(setfpscap, value)

        if ok then
            fpsApplied = true
            lastAppliedCap = value
            return true
        end

        return false, tostring(err)
    end

    -- Старые вызовы refresh могут остаться, например после
    -- сброса настроек. Теперь они только обновляют FPS.
    OPTAPI.refresh = function()
        local ok, message = applyFps()

        if not ok then
            warn("[Nyx FPS] " .. tostring(message))
        end

        return ok, message
    end

    OPTAPI.fps = OPTAPI.refresh

    OPTAPI.now = function()
        if stopped then
            return false, "Модуль остановлен"
        end

        if collectionRunning then
            return false, "Чистка уже выполняется"
        end

        local now = os.clock()

        if now - lastCollection < 60 then
            return false, "Повторная чистка доступна через "
                .. tostring(math.ceil(60 - (now - lastCollection)))
                .. " с"
        end

        if type(collectgarbage) ~= "function" then
            return false, "Сборка памяти недоступна"
        end

        collectionRunning = true
        lastCollection = now

        -- В Roblox/исполнителе команда collect может быть запрещена.
        -- Не заменяем её уничтожением игровых объектов.
        local ok, err = pcall(collectgarbage, "collect")

        collectionRunning = false

        if not ok then
            warn("[Nyx Memory] " .. tostring(err))
            return false, "Исполнитель запретил сборку памяти"
        end

        return true, "Запрос сборки Lua-памяти выполнен"
    end

    OPTAPI.undoAll = function()
        if stopped then return end
        stopped = true

        local ok, message = restoreFps()

        if not ok then
            warn("[Nyx FPS] " .. tostring(message))
        end
    end

    -- Независимо от cfg.OptOn.
    OPTAPI.refresh()
end
---------------------------------------------------------------- ОФОРМЛЕНИЕ МИРА
do
    local Lighting = game:GetService("Lighting")
    local stopped = false
    local shadowActive = false
    local skyActive = false
    local oldGlobalShadows

    local shadowSaved = setmetatable({}, { __mode = "k" })
    local atmosphereSaved = {}

    local correction = Instance.new("ColorCorrectionEffect")
    correction.Name = "NyxWorldCorrection"
    correction.Enabled = false
    correction.Parent = Lighting

    local atmosphere = Instance.new("Atmosphere")
    atmosphere.Name = "NyxGreyAtmosphere"
    atmosphere.Color = Color3.fromRGB(155, 155, 155)
    atmosphere.Decay = Color3.fromRGB(90, 90, 90)
    atmosphere.Density = 0.4
    atmosphere.Haze = 5
    atmosphere.Glare = 0

    local function applyShadow(object)
        if not shadowActive or not object:IsA("BasePart") then
            return
        end

        if shadowSaved[object] == nil then
            shadowSaved[object] = object.CastShadow
        end

        if object.CastShadow then
            object.CastShadow = false
        end
    end

    local function setShadows(enabled)
        if enabled == shadowActive then return end

        if enabled then
            oldGlobalShadows = Lighting.GlobalShadows
            shadowActive = true
            Lighting.GlobalShadows = false

            -- Один проход только при включении.
            -- Без повторного сканирования по таймеру.
            task.spawn(function()
                local objects = WS:GetDescendants()

                for index, object in ipairs(objects) do
                    if stopped or not shadowActive then return end
                    applyShadow(object)

                    if index % 200 == 0 then
                        task.wait()
                    end
                end
            end)
        else
            shadowActive = false

            for object, original in pairs(shadowSaved) do
                pcall(function()
                    if object.Parent then
                        object.CastShadow = original
                    end
                end)
            end
            table.clear(shadowSaved)

            if oldGlobalShadows ~= nil then
                Lighting.GlobalShadows = oldGlobalShadows
            end
        end
    end

    local function hideAtmosphere(object)
        if object == atmosphere or not object:IsA("Atmosphere") then
            return
        end

        atmosphereSaved[object] = object.Parent
        object.Parent = nil
    end

    local function setGreySky(enabled)
        if enabled == skyActive then return end
        skyActive = enabled

        if enabled then
            for _, object in ipairs(Lighting:GetChildren()) do
                hideAtmosphere(object)
            end
            atmosphere.Parent = Lighting
        else
            atmosphere.Parent = nil

            for object, parent in pairs(atmosphereSaved) do
                pcall(function()
                    -- Не возвращаем объект, уже перемещённый другим кодом.
                    if object.Parent == nil then
                        object.Parent = parent
                    end
                end)
            end
            table.clear(atmosphereSaved)
        end
    end

        local function refreshAppearance()
        if stopped then return end

        setShadows(cfg.NoShadowsOn == 1)
        setGreySky(cfg.GreySkyOn == 1)

        local function boundedNumber(value, fallback, minimum, maximum)
            if type(value) ~= "number"
                or value ~= value
                or value == math.huge
                or value == -math.huge then
                return fallback
            end

            return math.clamp(value, minimum, maximum)
        end

        local saturation = boundedNumber(
            cfg.WorldSaturation, 0, -1, 1
        )
        local grey = cfg.GreySkyOn == 1
        local tintEnabled = cfg.WorldTintOn == 1

        correction.Saturation = saturation
        correction.Brightness = grey and -0.12 or 0
        correction.Contrast = grey and 0.05 or 0

        correction.TintColor = tintEnabled
            and Color3.fromRGB(
                boundedNumber(cfg.WorldTintR, 255, 0, 255),
                boundedNumber(cfg.WorldTintG, 255, 0, 255),
                boundedNumber(cfg.WorldTintB, 255, 0, 255)
            )
            or Color3.new(1, 1, 1)

        correction.Enabled =
            grey or saturation ~= 0 or tintEnabled
    end


    local descendantsConnection = WS.DescendantAdded:Connect(function(object)
        if stopped then return end
        applyShadow(object)
    end)

    local lightingConnection = Lighting.ChildAdded:Connect(function(object)
        if not stopped and skyActive then
            hideAtmosphere(object)
        end
    end)

    -- Отслеживаем только 3 настройки, без покадрового обхода мира.
        local appearanceKeys = {
        "GreySkyOn",
        "NoShadowsOn",
        "WorldSaturation",
        "WorldTintOn",
        "WorldTintR",
        "WorldTintG",
        "WorldTintB",
    }

    local previousValues = {}
    local elapsed = 0

    local settingsConnection = RunService.Heartbeat:Connect(function(dt)
        if stopped then return end

        elapsed += dt
        if elapsed < 0.2 then return end
        elapsed = 0

        local changed = false

        for _, key in ipairs(appearanceKeys) do
            if previousValues[key] ~= cfg[key] then
                changed = true
                break
            end
        end

        if not changed then return end

        refreshAppearance()

        for _, key in ipairs(appearanceKeys) do
            previousValues[key] = cfg[key]
        end
    end)


    local previousCleanup = extras.cleanup

    function extras.cleanup()
        if not stopped then
            stopped = true
            settingsConnection:Disconnect()
            descendantsConnection:Disconnect()
            lightingConnection:Disconnect()

            setShadows(false)
            setGreySky(false)
            correction:Destroy()
            atmosphere:Destroy()
        end

        previousCleanup()
    end

    refreshAppearance()

    for _, key in ipairs(appearanceKeys) do
        previousValues[key] = cfg[key]
    end
end
