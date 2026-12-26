-- 👑 SAB RNG VIP - CYBER GOLD
-- DELTA MOBILE EDITION
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local C = {
    bg = Color3.fromRGB(10, 11, 18),
    panel = Color3.fromRGB(18, 20, 32),
    panel2 = Color3.fromRGB(28, 31, 48),
    gold = Color3.fromRGB(255, 195, 55),
    cyan = Color3.fromRGB(55, 220, 255),
    white = Color3.fromRGB(250, 250, 255),
    muted = Color3.fromRGB(145, 150, 175),
    green = Color3.fromRGB(55, 230, 145),
    red = Color3.fromRGB(250, 70, 90)
}
local colors = {
    {name = "GELB", color = Color3.fromRGB(255, 211, 65)},
    {name = "ROT", color = Color3.fromRGB(245, 70, 83)},
    {name = "BLAU", color = Color3.fromRGB(65, 145, 255)},
    {name = "LILA", color = Color3.fromRGB(180, 100, 255)},
    {name = "ORANGE", color = Color3.fromRGB(255, 145, 55)},
    {name = "GRÜN", color = Color3.fromRGB(55, 215, 125)}
}
local wins, losses = 5, 5
local history = {}
local lastPickedName = nil
local avoidLastMode = false
local UI_SCALE = 0.88
local parent = CoreGui
pcall(function()
    parent = gethui()
end)
local old = parent:FindFirstChild("SAB_RNG_VIP")
if old then old:Destroy() end
-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "SAB_RNG_VIP"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = parent
local function create(class, props, p)
    local obj = Instance.new(class)
    for k, v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = p
    return obj
end
local function round(obj, r)
    create("UICorner", {
        CornerRadius = UDim.new(0, r)
    }, obj)
end
local function label(p, txt, size, pos, ts, color, font, align)
    return create("TextLabel", {
        Size = size,
        Position = pos,
        BackgroundTransparency = 1,
        Text = txt,
        TextColor3 = color or C.white,
        TextSize = ts,
        Font = font or Enum.Font.Gotham,
        TextXAlignment = align or Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center
    }, p)
end
-- LOADING SCREEN
local loading = create("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundColor3 = C.bg,
    BorderSizePixel = 0
}, gui)
local loadingStroke = create("UIStroke", {
    Color = C.gold,
    Thickness = 2
}, loading)
label(
    loading,
    "👑 SAB RNG VIP",
    UDim2.new(1, 0, 0, 45),
    UDim2.new(0, 0, 0.35, 0),
    27,
    C.gold,
    Enum.Font.GothamBlack,
    Enum.TextXAlignment.Center
)
local loadingText = label(
    loading,
    "PLSS WAIT...",
    UDim2.new(1, 0, 0, 30),
    UDim2.new(0, 0, 0.46, 0),
    16,
    C.cyan,
    Enum.Font.GothamBold,
    Enum.TextXAlignment.Center
)
local loadingBarBG = create("Frame", {
    Size = UDim2.fromOffset(220, 7),
    Position = UDim2.new(0.5, -110, 0.55, 0),
    BackgroundColor3 = C.panel2
}, loading)
round(loadingBarBG, 5)
local loadingBar = create("Frame", {
    Size = UDim2.fromScale(0, 1),
    BackgroundColor3 = C.gold
}, loadingBarBG)
round(loadingBar, 5)
task.spawn(function()
    TweenService:Create(
        loadingBar,
        TweenInfo.new(1.3, Enum.EasingStyle.Quad),
        {Size = UDim2.fromScale(0.55, 1)}
    ):Play()
    task.wait(1.5)
    loadingText.Text = "CONNECTING TO SERVER..."
    loadingText.TextColor3 = C.gold
    TweenService:Create(
        loadingBar,
        TweenInfo.new(1.5, Enum.EasingStyle.Quad),
        {Size = UDim2.fromScale(1, 1)}
    ):Play()
    task.wait(1.7)
    loadingText.Text = "VIP LOADED SUCCESSFULLY!"
    loadingText.TextColor3 = C.green
    task.wait(0.7)
    TweenService:Create(
        loading,
        TweenInfo.new(0.4),
        {BackgroundTransparency = 1}
    ):Play()
    task.wait(0.4)
    loading:Destroy()
    -- MAIN WINDOW
    local main = create("Frame", {
        Size = UDim2.fromOffset(335, 430),
        Position = UDim2.new(0.5, 0, 0.5, 0),
        AnchorPoint = Vector2.new(0.5, 0.5),
        BackgroundColor3 = C.bg,
        BorderSizePixel = 0,
        ClipsDescendants = true
    }, gui)
    round(main, 18)
    local stroke = create("UIStroke", {
        Color = C.gold,
        Thickness = 2.2
    }, main)
    local strokeGrad = create("UIGradient", {
        Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, C.gold),
            ColorSequenceKeypoint.new(0.5, C.cyan),
            ColorSequenceKeypoint.new(1, C.gold)
        }
    }, stroke)
    local connection
    connection = RunService.RenderStepped:Connect(function(dt)
        if not main.Parent then
            connection:Disconnect()
            return
        end
        strokeGrad.Rotation =
            (strokeGrad.Rotation + 90 * dt) % 360
    end)
    local scaleObject = create("UIScale", {
        Scale = UI_SCALE
    }, main)
    local camera = workspace.CurrentCamera
    local function updateMobileScale()
        if not camera then return end
        local viewport = camera.ViewportSize
        UI_SCALE = math.clamp(
            math.min(viewport.X / 380, viewport.Y / 500),
            0.68,
            0.90
        )
        scaleObject.Scale = UI_SCALE
    end
    updateMobileScale()
    camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateMobileScale)
    -- HEADER
    local header = create("Frame", {
        Size = UDim2.new(1, 0, 0, 52),
        BackgroundColor3 = Color3.fromRGB(24, 26, 42),
        BorderSizePixel = 0
    }, main)
    round(header, 18)
    label(
        header,
        "👑 SAB RNG VIP",
        UDim2.fromOffset(210, 22),
        UDim2.fromOffset(16, 8),
        16,
        C.gold,
        Enum.Font.GothamBlack
    )
    label(
        header,
        "ULTIMATE VIP • CYBER GOLD",
        UDim2.fromOffset(210, 14),
        UDim2.fromOffset(16, 29),
        9,
        C.cyan,
        Enum.Font.GothamBold
    )
    local minimize = create("TextButton", {
        Size = UDim2.fromOffset(30, 30),
        Position = UDim2.new(1, -72, 0, 11),
        Text = "−",
        TextSize = 20,
        TextColor3 = C.white,
        BackgroundColor3 = C.panel2,
        Font = Enum.Font.GothamBold
    }, header)
    round(minimize, 9)
    local close = create("TextButton", {
        Size = UDim2.fromOffset(30, 30),
        Position = UDim2.new(1, -36, 0, 11),
        Text = "×",
        TextSize = 19,
        TextColor3 = C.white,
        BackgroundColor3 = C.red,
        Font = Enum.Font.GothamBold
    }, header)
    round(close, 9)
    -- DRAG
    local dragging = false
    local dragStart
    local startPos
    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = main.Position
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            local d = (input.Position - dragStart) / UI_SCALE
            main.Position = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + d.X,
                startPos.Y.Scale,
                startPos.Y.Offset + d.Y
            )
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    -- CONTENT
    local content = create("Frame", {
        Size = UDim2.new(1, 0, 1, -52),
        Position = UDim2.fromOffset(0, 52),
        BackgroundTransparency = 1
    }, main)
    local minimized = false
    minimize.MouseButton1Click:Connect(function()
        minimized = not minimized
        content.Visible = not minimized
        TweenService:Create(
            main,
            TweenInfo.new(0.2),
            {
                Size = minimized
                    and UDim2.fromOffset(335, 52)
                    or UDim2.fromOffset(335, 430)
            }
        ):Play()
    end)
    close.MouseButton1Click:Connect(function()
        gui:Destroy()
    end)
    -- COLOR PANEL
    local pickPanel = create("Frame", {
        Size = UDim2.new(1, -24, 0, 198),
        Position = UDim2.fromOffset(12, 12),
        BackgroundColor3 = C.panel
    }, content)
    round(pickPanel, 14)
    create("UIStroke", {
        Color = C.panel2,
        Thickness = 1
    }, pickPanel)
    label(
        pickPanel,
        "VIP EMPFOHLENE FARBE",
        UDim2.new(1, 0, 0, 20),
        UDim2.fromOffset(0, 6),
        10,
        C.muted,
        Enum.Font.GothamBold,
        Enum.TextXAlignment.Center
    )
    local colorBox = create("Frame", {
        Size = UDim2.new(1, -24, 0, 44),
        Position = UDim2.fromOffset(12, 28),
        BackgroundColor3 = C.panel2
    }, pickPanel)
    round(colorBox, 10)
    local pickedLabel = label(
        colorBox,
        "BEREIT ZUM WÜRFELN",
        UDim2.fromScale(1, 1),
        UDim2.fromOffset(0, 0),
        16,
        C.white,
        Enum.Font.GothamBlack,
        Enum.TextXAlignment.Center
    )
    -- ROLL BUTTON
    local rollBtn = create("TextButton", {
        Size = UDim2.new(1, -24, 0, 36),
        Position = UDim2.fromOffset(12, 80),
        BackgroundColor3 = C.gold,
        Text = "⚡ NEUE FARBE",
        TextColor3 = Color3.fromRGB(15, 15, 22),
        Font = Enum.Font.GothamBlack,
        TextSize = 12
    }, pickPanel)
    round(rollBtn, 10)
    -- SMART MODE
    local modeBtn = create("TextButton", {
        Size = UDim2.new(1, -24, 0, 26),
        Position = UDim2.fromOffset(12, 124),
        BackgroundColor3 = C.panel2,
        Text = "🎲 MODUS: ALLE 6 FARBEN",
        TextColor3 = C.cyan,
        Font = Enum.Font.GothamBold,
        TextSize = 10
    }, pickPanel)
    round(modeBtn, 7)
    modeBtn.MouseButton1Click:Connect(function()
        avoidLastMode = not avoidLastMode
        if avoidLastMode then
            modeBtn.Text = "🔄 LETZTE FARBE VERMEIDEN"
            modeBtn.TextColor3 = C.gold
        else
            modeBtn.Text = "🎲 MODUS: ALLE 6 FARBEN"
            modeBtn.TextColor3 = C.cyan
        end
    end)
    -- HISTORY
    label(
        pickPanel,
        "LETZTE:",
        UDim2.fromOffset(55, 22),
        UDim2.fromOffset(14, 160),
        9,
        C.muted,
        Enum.Font.GothamBold
    )
    local historyDots = {}
    for i = 1, 5 do
        local dot = create("Frame", {
            Size = UDim2.fromOffset(38, 18),
            Position = UDim2.fromOffset(65 + (i - 1) * 44, 162),
            BackgroundColor3 = C.panel2
        }, pickPanel)
        round(dot, 5)
        historyDots[i] = dot
    end
    local function addHistory(col)
        table.insert(history, 1, col)
        if #history > 5 then
            table.remove(history, 6)
        end
        for i = 1, 5 do
            if history[i] then
                historyDots[i].BackgroundColor3 = history[i]
            end
        end
    end
    -- INSTANT COLOR PICKER (NO ANIMATION)
    local rng = Random.new()
    rollBtn.MouseButton1Click:Connect(function()
        local pool = {}
        for _, c in ipairs(colors) do
            if not (avoidLastMode and c.name == lastPickedName) then
                table.insert(pool, c)
            end
        end
        local finalChoice = pool[
            rng:NextInteger(1, #pool)
        ]
        lastPickedName = finalChoice.name
        -- DIREKT ANZEIGEN
        colorBox.BackgroundColor3 = finalChoice.color
        pickedLabel.Text = "★ " .. finalChoice.name .. " ★"
        pickedLabel.TextColor3 = Color3.fromRGB(15, 15, 22)
        addHistory(finalChoice.color)
    end)
    -- STATS PANEL
    local statsPanel = create("Frame", {
        Size = UDim2.new(1, -24, 0, 148),
        Position = UDim2.fromOffset(12, 220),
        BackgroundColor3 = C.panel
    }, content)
    round(statsPanel, 14)
    create("UIStroke", {
        Color = C.panel2,
        Thickness = 1
    }, statsPanel)
    label(
        statsPanel,
        "VIP DUELL BILANZ",
        UDim2.fromOffset(150, 20),
        UDim2.fromOffset(14, 8),
        10,
        C.muted,
        Enum.Font.GothamBold
    )
    local winrateLabel = label(
        statsPanel,
        "SIEGRATE: 50%",
        UDim2.fromOffset(140, 20),
        UDim2.new(1, -154, 0, 8),
        10,
        C.gold,
        Enum.Font.GothamBlack,
        Enum.TextXAlignment.Right
    )
    local winCount = label(
        statsPanel,
        "5 SIEGE",
        UDim2.new(0.5, -12, 0, 32),
        UDim2.fromOffset(12, 32),
        16,
        C.green,
        Enum.Font.GothamBlack,
        Enum.TextXAlignment.Center
    )
    local lossCount = label(
        statsPanel,
        "5 NIEDERLAGEN",
        UDim2.new(0.5, -12, 0, 32),
        UDim2.new(0.5, 0, 0, 32),
        16,
        C.red,
        Enum.Font.GothamBlack,
        Enum.TextXAlignment.Center
    )
    local function updateStats()
        winCount.Text = wins ..
            (wins == 1 and " SIEG" or " SIEGE")
        lossCount.Text = losses ..
            (losses == 1 and " NIEDERLAGE" or " NIEDERLAGEN")
        local total = wins + losses
        local rate = total > 0 and wins / total * 100 or 0
        winrateLabel.Text =
            string.format("SIEGRATE: %.0f%%", rate)
    end
    local winBtn = create("TextButton", {
        Size = UDim2.new(0.5, -16, 0, 34),
        Position = UDim2.fromOffset(12, 70),
        BackgroundColor3 = Color3.fromRGB(28, 88, 62),
        Text = "+ SIEG",
        TextColor3 = C.green,
        Font = Enum.Font.GothamBlack,
        TextSize = 12
    }, statsPanel)
    round(winBtn, 9)
    local lossBtn = create("TextButton", {
        Size = UDim2.new(0.5, -16, 0, 34),
        Position = UDim2.new(0.5, 4, 0, 70),
        BackgroundColor3 = Color3.fromRGB(95, 32, 46),
        Text = "+ NIEDERLAGE",
        TextColor3 = C.red,
        Font = Enum.Font.GothamBlack,
        TextSize = 12
    }, statsPanel)
    round(lossBtn, 9)
    local resetBtn = create("TextButton", {
        Size = UDim2.new(1, -24, 0, 26),
        Position = UDim2.fromOffset(12, 112),
        BackgroundColor3 = C.panel2,
        Text = "↻ BILANZ ZURÜCKSETZEN",
        TextColor3 = C.muted,
        Font = Enum.Font.GothamBold,
        TextSize = 10
    }, statsPanel)
    round(resetBtn, 8)
    winBtn.MouseButton1Click:Connect(function()
        wins += 1
        updateStats()
    end)
    lossBtn.MouseButton1Click:Connect(function()
        losses += 1
        updateStats()
    end)
    resetBtn.MouseButton1Click:Connect(function()
        wins = 0
        losses = 0
        updateStats()
    end)
    updateStats()
end)
print("👑 SAB RNG VIP LOADING...")