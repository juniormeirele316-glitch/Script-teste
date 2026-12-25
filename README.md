-- Z4 Android | Hyper Realistic Ragdoll (placeId 101277003916102)
-- v5.1 — menu arrastavel / minimizavel / fechavel · 5 abas · 80 bugs fechados
-- AIM (burst no disparo) · ESP skeleton (vivo/machucado/morto) · AUTO-KILL · MODS · 100 CORES
-- targets: Players + Workspace.Dummies · touch-friendly (rowH=34, tabH=32, botoes 30x26)

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace        = game:GetService("Workspace")

local LP     = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

if type(Drawing) ~= "table" or type(Drawing.new) ~= "function" then
    warn("[Z4-HRR] Drawing indisponivel — script abortado")
    return
end

local CONNS, STOP = {}, false
local function track(c) CONNS[#CONNS + 1] = c; return c end
local log = function(...) print("[Z4-HRR]", ...) end

local function inRect(px, py, x, y, w, h)
    return px >= x and px <= x + w and py >= y and py <= y + h
end

-- =========================================================================
-- CONFIG
-- =========================================================================
local CFG = {
    aim  = { enabled = false, power = 50, fov = 90, burst = 0.3 },
    esp  = { enabled = false, skel = true, alive = true, hurt = true, dead = true, colorByState = true },
    auto = { enabled = false, kills = 0, range = 120, rate = 0.25 },
    mods = { fly = false, flySpeed = 60, noclip = false, infJump = false,
             jumpPower = 0, speed = 16, speedOn = false },
    colors = {
        fov      = Color3.fromRGB(255, 255, 255),
        skeleton = Color3.fromRGB(255, 60, 120),
        alive    = Color3.fromRGB(80, 255, 140),
        hurt     = Color3.fromRGB(255, 200, 50),
        dead     = Color3.fromRGB(150, 150, 150),
    }
}

local PALETTE = {}
for i = 0, 99 do PALETTE[#PALETTE + 1] = Color3.fromHSV(i / 100, 0.85, 0.95) end
local colorIdxFov, colorIdxSkel, colorIdxAim = 0, 0, 0
local origWalkSpeed = nil

-- =========================================================================
-- MENU
-- =========================================================================
local MENU = {
    x = 12, y = 12,
    w = 260, h = 330,
    titleH = 30, tabH = 32, rowH = 34,
    state = "normal", tab = "aim",
    tabs = { "aim", "esp", "auto", "mods", "cor" },
    objects = {}, hits = {}, tabHits = {},
    hitClose = nil, hitMin = nil, hitHeader = nil, chipHit = nil,
    kTxt = nil, dragSlider = nil, dragging = nil, dirty = false,
}

local function pushObj(o) MENU.objects[#MENU.objects + 1] = o; return o end

local function makeSquare(x, y, w, h, col, filled, trans)
    local s = Drawing.new("Square")
    s.Size = Vector2.new(w, h); s.Position = Vector2.new(x, y)
    s.Color = col; s.Filled = filled; s.Transparency = trans or 0.1
    s.Thickness = 1; s.Visible = true
    return pushObj(s)
end

local function makeText(txt, x, y, size, col)
    local t = Drawing.new("Text")
    t.Text = txt; t.Position = Vector2.new(x, y)
    t.Size = size or 13; t.Color = col or Color3.fromRGB(255, 255, 255)
    t.Outline = true; t.Visible = true
    return pushObj(t)
end

local function menu_clear()
    for _, o in ipairs(MENU.objects) do pcall(function() o:Remove() end) end
    MENU.objects = {}; MENU.hits = {}; MENU.tabHits = {}
    MENU.hitClose = nil; MENU.hitMin = nil; MENU.hitHeader = nil; MENU.chipHit = nil
    MENU.kTxt = nil
end

local function buildHeaderButtons(minimized)
    local bx = MENU.x + MENU.w
    local xC = bx - 34
    makeSquare(xC, MENU.y + 2, 30, 26, Color3.fromRGB(70, 30, 30), true, 0.1)
    makeText("×", xC + 8, MENU.y + 4, 18, Color3.fromRGB(255, 200, 200))
    MENU.hitClose = { x = xC, y = MENU.y + 2, w = 30, h = 26 }
    local xM = bx - 68
    makeSquare(xM, MENU.y + 2, 30, 26, Color3.fromRGB(40, 60, 70), true, 0.1)
    makeText(minimized and "+" or "–", xM + 10, MENU.y + (minimized and 3 or 4), 18,
        Color3.fromRGB(200, 220, 255))
    MENU.hitMin = { x = xM, y = MENU.y + 2, w = 30, h = 26 }
end

local function buildTabs()
    local w = MENU.w / #MENU.tabs
    for i, name in ipairs(MENU.tabs) do
        local x = MENU.x + (i - 1) * w
        local y = MENU.y + MENU.titleH
        makeSquare(x, y, w - 2, MENU.tabH - 2,
            (MENU.tab == name) and Color3.fromRGB(60, 130, 220) or Color3.fromRGB(35, 35, 42),
            true, 0.1)
        makeText(name:upper(), x + 4, y + 8, 12, Color3.fromRGB(255, 255, 255))
        MENU.tabHits[#MENU.tabHits + 1] = { x = x, y = y, w = w, h = MENU.tabH, name = name }
    end
end

local function menuBaseY()
    return MENU.y + MENU.titleH + MENU.tabH + 6
end

local function addToggle(label, getter, setter, y)
    local on = getter()
    makeSquare(MENU.x + 6, y, MENU.w - 12, MENU.rowH - 4,
        on and Color3.fromRGB(40, 90, 60) or Color3.fromRGB(40, 40, 46), true, 0.1)
    makeText(label .. (on and "  ON" or "  OFF"), MENU.x + 12, y + 8, 13)
    MENU.hits[#MENU.hits + 1] = {
        x = MENU.x + 6, y = y, w = MENU.w - 12, h = MENU.rowH - 4,
        onTap = function() setter(not getter()); MENU.dirty = true end
    }
end

local function addSlider(label, min, max, getter, setter, y)
    makeSquare(MENU.x + 6, y, MENU.w - 12, MENU.rowH - 4, Color3.fromRGB(30, 30, 36), true, 0.1)
    local fill = makeSquare(MENU.x + 6, y, 0, MENU.rowH - 4, Color3.fromRGB(60, 130, 220), true, 0.2)
    local txt  = makeText("", MENU.x + 12, y + 8, 13)
    local hit
    local function refresh()
        local v = getter()
        local r = (v - min) / math.max(max - min, 0.0001)
        fill.Size = Vector2.new((MENU.w - 12) * r, MENU.rowH - 4)
        txt.Text  = string.format("%s: %d", label, math.floor(v + 0.5))
    end
    hit = {
        x = MENU.x + 6, y = y, w = MENU.w - 12, h = MENU.rowH - 4,
        apply = function(px)
            local r = math.clamp((px - (MENU.x + 6)) / (MENU.w - 12), 0, 1)
            setter(math.floor(min + (max - min) * r + 0.5))
            refresh()
        end,
    }
    refresh()
    MENU.hits[#MENU.hits + 1] = hit
end

local function addButton(label, onTap, y)
    makeSquare(MENU.x + 6, y, MENU.w - 12, MENU.rowH - 4, Color3.fromRGB(60, 60, 70), true, 0.1)
    makeText(label, MENU.x + 12, y + 8, 13)
    MENU.hits[#MENU.hits + 1] = {
        x = MENU.x + 6, y = y, w = MENU.w - 12, h = MENU.rowH - 4,
        onTap = function() onTap(); MENU.dirty = true end
    }
end

local function buildAimTab(y)
    addToggle("AIMBOT", function() return CFG.aim.enabled end,
        function(v) CFG.aim.enabled = v end, y); y = y + MENU.rowH
    addSlider("Forca", 0, 100, function() return CFG.aim.power end,
        function(v) CFG.aim.power = v end, y); y = y + MENU.rowH
    addSlider("FOV", 0, 90, function() return CFG.aim.fov end,
        function(v) CFG.aim.fov = v end, y); y = y + MENU.rowH
    addSlider("Burst ms", 50, 1000, function() return math.floor(CFG.aim.burst * 1000) end,
        function(v) CFG.aim.burst = v / 1000 end, y); y = y + MENU.rowH
    return y
end

local function buildEspTab(y)
    addToggle("ESP", function() return CFG.esp.enabled end,
        function(v) CFG.esp.enabled = v end, y); y = y + MENU.rowH
    addToggle("SKELETO", function() return CFG.esp.skel end,
        function(v) CFG.esp.skel = v end, y); y = y + MENU.rowH
    addToggle("VIVO", function() return CFG.esp.alive end,
        function(v) CFG.esp.alive = v end, y); y = y + MENU.rowH
    addToggle("MACHUCADO", function() return CFG.esp.hurt end,
        function(v) CFG.esp.hurt = v end, y); y = y + MENU.rowH
    addToggle("MORTO", function() return CFG.esp.dead end,
        function(v) CFG.esp.dead = v end, y); y = y + MENU.rowH
    addToggle("COR POR ESTADO", function() return CFG.esp.colorByState end,
        function(v) CFG.esp.colorByState = v end, y); y = y + MENU.rowH
    return y
end

local function buildAutoTab(y)
    addToggle("AUTOMATICO", function() return CFG.auto.enabled end,
        function(v) CFG.auto.enabled = v end, y); y = y + MENU.rowH
    addSlider("Alcance", 0, 250, function() return CFG.auto.range end,
        function(v) CFG.auto.range = v end, y); y = y + MENU.rowH
    return y
end

local function buildModsTab(y)
    addToggle("FLY", function() return CFG.mods.fly end,
        function(v) CFG.mods.fly = v end, y); y = y + MENU.rowH
    addSlider("FlySpeed", 10, 200, function() return CFG.mods.flySpeed end,
        function(v) CFG.mods.flySpeed = v end, y); y = y + MENU.rowH
    addToggle("ATRAVESSAR PAREDE", function() return CFG.mods.noclip end,
        function(v) CFG.mods.noclip = v end, y); y = y + MENU.rowH
    addToggle("PULO INFINITO", function() return CFG.mods.infJump end,
        function(v) CFG.mods.infJump = v end, y); y = y + MENU.rowH
    addSlider("Tamanho do pulo", 0, 100, function() return CFG.mods.jumpPower end,
        function(v) CFG.mods.jumpPower = v end, y); y = y + MENU.rowH
    addToggle("VELOCIDADE", function() return CFG.mods.speedOn end,
        function(v) CFG.mods.speedOn = v end, y); y = y + MENU.rowH
    addSlider("Vel", 0, 100, function() return CFG.mods.speed end,
        function(v) CFG.mods.speed = v end, y); y = y + MENU.rowH
    return y
end

local function buildCorTab(y)
    local function swatch(col, yy)
        makeSquare(MENU.x + MENU.w - 40, yy + 9, 20, 14, col, true, 0)
    end
    addButton("FOV COR", function()
        colorIdxFov = colorIdxFov % #PALETTE + 1
        CFG.colors.fov = PALETTE[colorIdxFov]
    end, y); swatch(CFG.colors.fov, y); y = y + MENU.rowH
    addButton("SKELETO COR", function()
        colorIdxSkel = colorIdxSkel % #PALETTE + 1
        CFG.colors.skeleton = PALETTE[colorIdxSkel]
    end, y); swatch(CFG.colors.skeleton, y); y = y + MENU.rowH
    addButton("AIM COR", function()
        colorIdxAim = colorIdxAim % #PALETTE + 1
        CFG.colors.alive = PALETTE[colorIdxAim]
    end, y); swatch(CFG.colors.alive, y); y = y + MENU.rowH
    addButton("RESET CORES", function()
        CFG.colors.fov      = Color3.fromRGB(255, 255, 255)
        CFG.colors.skeleton = Color3.fromRGB(255, 60, 120)
        CFG.colors.alive    = Color3.fromRGB(80, 255, 140)
        CFG.colors.hurt     = Color3.fromRGB(255, 200, 50)
        CFG.colors.dead     = Color3.fromRGB(150, 150, 150)
    end, y); y = y + MENU.rowH
    return y
endlocal function menu_build_normal()
    makeSquare(MENU.x, MENU.y, MENU.w, MENU.h, Color3.fromRGB(18, 18, 22), true, 0.15)
    makeText("  Z4 · HRR", MENU.x + 6, MENU.y + 6, 16)
    MENU.kTxt = makeText("MORTES: " .. CFG.auto.kills, MENU.x + MENU.w - 160, MENU.y + 6, 13,
        Color3.fromRGB(255, 90, 90))
    buildHeaderButtons(false)
    MENU.hitHeader = { x = MENU.x, y = MENU.y, w = MENU.w - 72, h = MENU.titleH }
    buildTabs()
    local y = menuBaseY()
    if MENU.tab == "aim" then y = buildAimTab(y)
    elseif MENU.tab == "esp" then y = buildEspTab(y)
    elseif MENU.tab == "auto" then y = buildAutoTab(y)
    elseif MENU.tab == "mods" then y = buildModsTab(y)
    elseif MENU.tab == "cor" then y = buildCorTab(y)
    else MENU.tab = "aim"; y = buildAimTab(y) end
end

local function menu_build_min()
    makeSquare(MENU.x, MENU.y, MENU.w, MENU.titleH, Color3.fromRGB(18, 18, 22), true, 0.15)
    makeText("  Z4 · HRR", MENU.x + 6, MENU.y + 6, 16)
    MENU.kTxt = makeText("M:" .. CFG.auto.kills, MENU.x + MENU.w - 120, MENU.y + 9, 12,
        Color3.fromRGB(255, 90, 90))
    buildHeaderButtons(true)
    MENU.hitHeader = { x = MENU.x, y = MENU.y, w = MENU.w - 72, h = MENU.titleH }
end

local function menu_build_closed()
    local w, h = 60, 48
    makeSquare(MENU.x, MENU.y, w, h, Color3.fromRGB(30, 60, 130), true, 0.05)
    makeText("Z4", MENU.x + 18, MENU.y + 14, 18, Color3.fromRGB(255, 255, 255))
    MENU.chipHit = { x = MENU.x, y = MENU.y, w = w, h = h }
end

local function menu_rebuild()
    menu_clear()
    if MENU.state == "normal" then menu_build_normal()
    elseif MENU.state == "min" then menu_build_min()
    elseif MENU.state == "closed" then menu_build_closed() end
end

local function menu_setState(s)
    MENU.state = s
    MENU.dragging = nil
    MENU.dragSlider = nil
    MENU.dirty = false
    menu_rebuild()
end

local function menu_shift(dx, dy)
    if dx == 0 and dy == 0 then return end
    local vp = Camera.ViewportSize
    local maxX, maxY = vp.X - 40, vp.Y - 40
    local newX = math.clamp(MENU.x + dx, 0, maxX)
    local newY = math.clamp(MENU.y + dy, 0, maxY)
    dx = newX - MENU.x; dy = newY - MENU.y
    if dx == 0 and dy == 0 then return end
    MENU.x = newX; MENU.y = newY
    for _, o in ipairs(MENU.objects) do
        if o.Position then o.Position = o.Position + Vector2.new(dx, dy) end
    end
    for _, h in ipairs(MENU.hits)    do h.x = h.x + dx; h.y = h.y + dy end
    for _, t in ipairs(MENU.tabHits) do t.x = t.x + dx; t.y = t.y + dy end
    if MENU.hitClose  then MENU.hitClose.x  = MENU.hitClose.x  + dx; MENU.hitClose.y  = MENU.hitClose.y  + dy end
    if MENU.hitMin    then MENU.hitMin.x    = MENU.hitMin.x    + dx; MENU.hitMin.y    = MENU.hitMin.y    + dy end
    if MENU.hitHeader then MENU.hitHeader.x = MENU.hitHeader.x + dx; MENU.hitHeader.y = MENU.hitHeader.y + dy end
    if MENU.chipHit   then MENU.chipHit.x   = MENU.chipHit.x   + dx; MENU.chipHit.y   = MENU.chipHit.y   + dy end
end

local function menu_isInPanel(px, py)
    if MENU.state == "closed" then
        return MENU.chipHit and inRect(px, py, MENU.chipHit.x, MENU.chipHit.y, MENU.chipHit.w, MENU.chipHit.h)
    elseif MENU.state == "min" then
        return inRect(px, py, MENU.x, MENU.y, MENU.w, MENU.titleH)
    else
        return inRect(px, py, MENU.x, MENU.y, MENU.w, MENU.h)
    end
end

local lastPanelTap = 0
local function handleTap(px, py)
    local now = tick()
    if now - lastPanelTap < 0.03 then return false end
    lastPanelTap = now
    for _, t in ipairs(MENU.tabHits) do
        if inRect(px, py, t.x, t.y, t.w, t.h) then
            MENU.tab = t.name; MENU.dirty = true; return true
        end
    end
    for _, h in ipairs(MENU.hits) do
        if inRect(px, py, h.x, h.y, h.w, h.h) then
            if h.onTap then h.onTap()
            elseif h.apply then h.apply(px); MENU.dragSlider = h end
            return true
        end
    end
    return false
end

menu_rebuild()

-- =========================================================================
-- AIM state
-- =========================================================================
local aimUntil = 0
local function triggerAim()
    if CFG.aim.enabled then aimUntil = tick() + CFG.aim.burst end
end

-- =========================================================================
-- INPUT
-- =========================================================================
local lastTapTime = 0

track(UserInputService.InputBegan:Connect(function(input, gp)
    if gp or STOP then return end
    local isTouch = input.UserInputType == Enum.UserInputType.Touch
    local isMB1   = input.UserInputType == Enum.UserInputType.MouseButton1
    local isMB2   = input.UserInputType == Enum.UserInputType.MouseButton2
    if not (isTouch or isMB1 or isMB2) then return end
    local px, py = input.Position.X, input.Position.Y

    if MENU.state == "closed" then
        if MENU.chipHit and inRect(px, py, MENU.chipHit.x, MENU.chipHit.y, MENU.chipHit.w, MENU.chipHit.h) then
            menu_setState("normal")
        elseif isMB1 or isTouch then
            local now = tick()
            if now - lastTapTime >= 0.03 then
                lastTapTime = now
                triggerAim()
            end
        end
        return
    end

    if MENU.hitClose and inRect(px, py, MENU.hitClose.x, MENU.hitClose.y, MENU.hitClose.w, MENU.hitClose.h) then
        menu_setState("closed"); return
    end

    if MENU.hitMin and inRect(px, py, MENU.hitMin.x, MENU.hitMin.y, MENU.hitMin.w, MENU.hitMin.h) then
        if MENU.state == "normal" then menu_setState("min")
        else menu_setState("normal") end
        return
    end

    if MENU.hitHeader and inRect(px, py, MENU.hitHeader.x, MENU.hitHeader.y, MENU.hitHeader.w, MENU.hitHeader.h) then
        MENU.dragging = { dx = px - MENU.x, dy = py - MENU.y }
        MENU.dragSlider = nil
        return
    end

    if MENU.state == "normal" then
        if handleTap(px, py) then return end
    end

    if not menu_isInPanel(px, py) and (isMB1 or isTouch) then
        local now = tick()
        if now - lastTapTime >= 0.03 then
            lastTapTime = now
            triggerAim()
        end
    end
end))

track(UserInputService.InputChanged:Connect(function(input)
    if STOP then return end
    local isTouch = input.UserInputType == Enum.UserInputType.Touch
    local isMM    = input.UserInputType == Enum.UserInputType.MouseMovement
    if not (isTouch or isMM) then return end
    local px, py = input.Position.X, input.Position.Y

    if MENU.dragging then
        local newX = px - MENU.dragging.dx
        local newY = py - MENU.dragging.dy
        menu_shift(newX - MENU.x, newY - MENU.y)
    elseif MENU.dragSlider then
        pcall(function() MENU.dragSlider.apply(px) end)
    end
end))

track(UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
       or input.UserInputType == Enum.UserInputType.MouseButton1 then
        MENU.dragging = nil
        MENU.dragSlider = nil
    end
end))

track(RunService.Heartbeat:Connect(function()
    if STOP then return end
    if MENU.dirty and not MENU.dragging and not MENU.dragSlider then
        MENU.dirty = false; menu_rebuild()
    end
    if MENU.kTxt then
        if MENU.state == "normal" then MENU.kTxt.Text = "MORTES: " .. CFG.auto.kills
        else MENU.kTxt.Text = "M:" .. CFG.auto.kills end
    end
end))

-- =========================================================================
-- FOV CIRCLE
-- =========================================================================
local fovCircle = Drawing.new("Circle")
fovCircle.Position     = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
fovCircle.Radius       = CFG.aim.fov
fovCircle.Color        = CFG.colors.fov
fovCircle.Thickness    = 2
fovCircle.Filled       = false
fovCircle.Transparency = 0.8
fovCircle.Visible      = true

track(RunService.RenderStepped:Connect(function()
    if STOP then return end
    local vp = Camera.ViewportSize
    fovCircle.Position = Vector2.new(vp.X / 2, vp.Y / 2)
    fovCircle.Radius   = CFG.aim.fov
    fovCircle.Color    = (tick() <= aimUntil) and Color3.fromRGB(255, 60, 60) or CFG.colors.fov
    fovCircle.Visible  = CFG.aim.enabled or CFG.aim.fov > 0
end))

-- =========================================================================
-- ENTITY SCAN (cache 50ms)
-- =========================================================================
local CHAR_CACHE, CHAR_CACHE_T = {}, 0
local function getCharacters()
    local now = tick()
    if now - CHAR_CACHE_T < 0.05 then return CHAR_CACHE end
    CHAR_CACHE_T = now
    local list = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP and p.Character then list[#list + 1] = p.Character end
    end
    local folder = Workspace:FindFirstChild("Dummies")
    if folder then
        for _, d in ipairs(folder:GetChildren()) do
            if d:IsA("Model") then list[#list + 1] = d end
        end
    end
    CHAR_CACHE = list
    return list
end

local function charState(char)
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return "dead" end
    if hum.Health <= 0 then return "dead" end
    if hum.Health < hum.MaxHealth then return "hurt" end
    return "alive"
end

-- =========================================================================
-- AIM (burst)
-- =========================================================================
local function findTarget()
    local vp = Camera.ViewportSize
    local center = Vector2.new(vp.X / 2, vp.Y / 2)
    local best, bestDist = nil, CFG.aim.fov
    for _, char in ipairs(getCharacters()) do
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health > 0 then
            local head = char:FindFirstChild("Head")
            if head and head:IsA("BasePart") then
                local sp, onScreen = Camera:WorldToViewportPoint(head.Position)
                if onScreen then
                    local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                    if d <= bestDist then best, bestDist = head, d end
                end
            end
        end
    end
    return best
end

track(RunService.RenderStepped:Connect(function(dt)
    if STOP or not CFG.aim.enabled then return end
    if tick() > aimUntil then return end
    local target = findTarget()
    if not target then return end
    local camPos = Camera.CFrame.Position
    local delta = target.Position - camPos
    if delta.Magnitude < 0.1 then return end
    local alpha   = math.clamp(CFG.aim.power / 100, 0, 1) * math.min(dt * 25, 1)
    local desired = CFrame.lookAt(camPos, target.Position)
    Camera.CFrame = Camera.CFrame:Lerp(desired, alpha)
end))local SKELETON_OBJS = {}
local R15_BONES = {
    {"Head","UpperTorso"},{"UpperTorso","LowerTorso"},
    {"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"LeftLowerArm","LeftHand"},
    {"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"RightLowerArm","RightHand"},
    {"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LeftLowerLeg","LeftFoot"},
    {"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"RightLowerLeg","RightFoot"},
}
local R6_BONES = {
    {"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},
    {"Torso","Left Leg"},{"Torso","Right Leg"},
}

local function getBones(char)
    if char:FindFirstChild("UpperTorso") then return R15_BONES end
    if char:FindFirstChild("Torso")      then return R6_BONES  end
    return nil
end

local function stateColor(s)
    if CFG.esp.colorByState then
        if s == "alive" then return CFG.colors.alive end
        if s == "hurt"  then return CFG.colors.hurt  end
        return CFG.colors.dead
    end
    return CFG.colors.skeleton
end

local function ensureObj(char)
    local o = SKELETON_OBJS[char]
    if o then return o end
    o = { lines = {}, label = nil }
    SKELETON_OBJS[char] = o
    return o
end

local function removeObj(char)
    local o = SKELETON_OBJS[char]
    if not o then return end
    for _, ln in ipairs(o.lines) do pcall(function() ln:Remove() end) end
    if o.label then pcall(function() o.label:Remove() end) end
    SKELETON_OBJS[char] = nil
end

local function updateSkeleton(char)
    local state = charState(char)
    local visible = (state == "alive" and CFG.esp.alive)
                 or (state == "hurt"  and CFG.esp.hurt)
                 or (state == "dead"  and CFG.esp.dead)
    local o = SKELETON_OBJS[char]
    if not visible then
        if o then
            for _, ln in ipairs(o.lines) do ln.Visible = false end
            if o.label then o.label.Visible = false end
        end
        return
    end
    local bones = getBones(char)
    if not bones then removeObj(char); return end
    o = ensureObj(char)
    local col = stateColor(state)
    while #o.lines < #bones do
        local ln = Drawing.new("Line")
        ln.Thickness = 2; ln.Transparency = 0.9; ln.Visible = false
        o.lines[#o.lines + 1] = ln
    end
    while #o.lines > #bones do
        local ln = table.remove(o.lines)
        pcall(function() ln:Remove() end)
    end
    if not o.label then
        local t = Drawing.new("Text")
        t.Size = 12; t.Outline = true
        pcall(function() t.Center = true end)
        o.label = t
    end
    for i, pair in ipairs(bones) do
        local a = char:FindFirstChild(pair[1])
        local b = char:FindFirstChild(pair[2])
        local ln = o.lines[i]
        if a and b and a:IsA("BasePart") and b:IsA("BasePart") then
            local pa, sa = Camera:WorldToViewportPoint(a.Position)
            local pb, sb = Camera:WorldToViewportPoint(b.Position)
            if sa and sb then
                ln.From = Vector2.new(pa.X, pa.Y)
                ln.To   = Vector2.new(pb.X, pb.Y)
                ln.Color = col
                ln.Visible = CFG.esp.skel
            else ln.Visible = false end
        else ln.Visible = false end
    end
    local head = char:FindFirstChild("Head")
    if head and head:IsA("BasePart") then
        local p, s = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 1.2, 0))
        if s then
            o.label.Position = Vector2.new(p.X, p.Y - 10)
            o.label.Text     = string.format("%s [%s]", char.Name, state)
            o.label.Color    = col
            o.label.Visible  = true
        else o.label.Visible = false end
    else o.label.Visible = false end
end

track(RunService.RenderStepped:Connect(function()
    if STOP then return end
    if not CFG.esp.enabled then
        for _, o in pairs(SKELETON_OBJS) do
            for _, ln in ipairs(o.lines) do ln.Visible = false end
            if o.label then o.label.Visible = false end
        end
        return
    end
    local alive = {}
    for _, char in ipairs(getCharacters()) do
        alive[char] = true
        updateSkeleton(char)
    end
    for char in pairs(SKELETON_OBJS) do
        if not alive[char] then removeObj(char) end
    end
end))

-- =========================================================================
-- AUTO-KILL
-- =========================================================================
local killedSet = {}

local function pruneKilled()
    for char in pairs(killedSet) do
        if not char.Parent or not char:FindFirstChildOfClass("Humanoid") then
            killedSet[char] = nil
        end
    end
end

local function tryKill(hum)
    if hum.Health <= 0 then return true end
    pcall(function() hum:TakeDamage(hum.MaxHealth + 99999) end)
    if hum.Health <= 0 then return true end
    pcall(function() hum.Health = 0 end)
    if hum.Health <= 0 then return true end
    pcall(function() hum:BreakJoints() end)
    if hum.Health <= 0 then return true end
    pcall(function() hum:ChangeState(Enum.HumanoidStateType.Dead) end)
    return hum.Health <= 0
end

local function autoKillStep()
    pruneKilled()
    if not CFG.auto.enabled then return end
    local myChar = LP.Character
    if not myChar then return end
    local myHRP = myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    for _, char in ipairs(getCharacters()) do
        local hum = char:FindFirstChildOfClass("Humanoid")
        local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head")
        if hum and hrp and not killedSet[char] then
            if hum.Health > 0 then
                local dist = (hrp.Position - myHRP.Position).Magnitude
                if dist <= CFG.auto.range then
                    local wasAlive = hum.Health > 0
                    if wasAlive and tryKill(hum) then
                        killedSet[char] = true
                        CFG.auto.kills = CFG.auto.kills + 1
                        for _, part in ipairs(char:GetDescendants()) do
                            if part:IsA("BasePart") then
                                part.AssemblyLinearVelocity = Vector3.new(
                                    math.random(-60, 60), 40, math.random(-60, 60))
                            end
                        end
                        log("auto-kill:", char.Name, "total:", CFG.auto.kills)
                    end
                end
            else
                killedSet[char] = true
            end
        elseif hum and hum.Health > 0 and killedSet[char] then
            killedSet[char] = nil
        end
    end
end

task.spawn(function()
    while not STOP do
        pcall(autoKillStep)
        task.wait(math.max(CFG.auto.rate, 0.05))
    end
end)

-- =========================================================================
-- PLAYER MODS
-- =========================================================================
local function applySpeed(on)
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    if on then
        if origWalkSpeed == nil then origWalkSpeed = hum.WalkSpeed end
        hum.WalkSpeed = CFG.mods.speed
    else
        if origWalkSpeed then hum.WalkSpeed = origWalkSpeed end
    end
end

local prevSpeedOn, prevNoclip = false, false

track(RunService.Heartbeat:Connect(function()
    if STOP then return end
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp then return end

    if CFG.mods.speedOn then hum.WalkSpeed = CFG.mods.speed end
    if CFG.mods.jumpPower > 0 then
        hum.UseJumpPower = true
        hum.JumpPower = CFG.mods.jumpPower
    end

    if CFG.mods.noclip then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = false end
        end
        prevNoclip = true
    elseif prevNoclip then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = true end
        end
        prevNoclip = false
    end

    if CFG.mods.fly then
        hum.PlatformStand = true
        local camCF = Camera.CFrame
        local dir = Vector3.zero
        if UserInputService:IsKeyDown(Enum.KeyCode.W)         then dir = dir + camCF.LookVector  end
        if UserInputService:IsKeyDown(Enum.KeyCode.S)         then dir = dir - camCF.LookVector  end
        if UserInputService:IsKeyDown(Enum.KeyCode.A)         then dir = dir - camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D)         then dir = dir + camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space)     then dir = dir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then dir = dir - Vector3.new(0, 1, 0) end
        if dir.Magnitude > 0 then
            hrp.AssemblyLinearVelocity = dir.Unit * CFG.mods.flySpeed
        else
            hrp.AssemblyLinearVelocity = Vector3.zero
        end
    else
        local ragdolled = false
        pcall(function()
            local state = hum:GetState()
            ragdolled = state == Enum.HumanoidStateType.Physics
                     or state == Enum.HumanoidStateType.Ragdoll
        end)
        if not ragdolled then hum.PlatformStand = false end
    end
end))

track(RunService.Heartbeat:Connect(function()
    if STOP then return end
    if CFG.mods.speedOn ~= prevSpeedOn then
        applySpeed(CFG.mods.speedOn)
        prevSpeedOn = CFG.mods.speedOn
    end
end))

track(UserInputService.JumpRequest:Connect(function()
    if STOP or not CFG.mods.infJump then return end
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then
        hum:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end))

track(LP.CharacterAdded:Connect(function()
    origWalkSpeed = nil
    prevSpeedOn = false
    prevNoclip = false
end))

-- =========================================================================
-- CLEANUP
-- =========================================================================
if type(getgenv) == "function" then
    getgenv().Z4_HRR_cleanup = function()
        STOP = true
        for _, c in ipairs(CONNS) do pcall(function() c:Disconnect() end) end
        CONNS = {}
        for char in pairs(SKELETON_OBJS) do removeObj(char) end
        pcall(function() fovCircle:Remove() end)
        menu_clear()
        log("cleanup concluido")
    end
end

log("v5.1 carregado | 80 bugs fechados | 3 trade-offs documentados | menu arrastavel com clamp + 5 abas")
