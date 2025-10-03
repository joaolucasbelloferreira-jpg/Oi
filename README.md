local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Playing = false

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "TestESP_GUI"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 200)
Frame.Position = UDim2.new(0.5, -125, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "ESP & AutoKill"
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20

local CloseBtn = Instance.new("TextButton", Frame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(150,50,50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
end)

local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0,100,0,30)
OpenBtn.Position = UDim2.new(0.5, -50, 0.8, 0)
OpenBtn.Text = "Abrir GUI"
OpenBtn.BackgroundColor3 = Color3.fromRGB(50,150,50)
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Visible = false
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

Frame:GetPropertyChangedSignal("Visible"):Connect(function()
    OpenBtn.Visible = not Frame.Visible
end)

local ESPBtn = Instance.new("TextButton", Frame)
ESPBtn.Size = UDim2.new(0.8, 0, 0, 30)
ESPBtn.Position = UDim2.new(0.1, 0, 0, 40)
ESPBtn.Text = "ESP: OFF"
ESPBtn.BackgroundColor3 = Color3.fromRGB(50,50,150)
ESPBtn.TextColor3 = Color3.new(1,1,1)
local ESPOn = false

local KillBtn = Instance.new("TextButton", Frame)
KillBtn.Size = UDim2.new(0.8, 0, 0, 30)
KillBtn.Position = UDim2.new(0.1, 0, 0, 80)
KillBtn.Text = "AutoKill: OFF"
KillBtn.BackgroundColor3 = Color3.fromRGB(150,150,50)
KillBtn.TextColor3 = Color3.new(1,1,1)
local KillOn = false

-- ESP Functionality
local ESPObjects = {}

function AddESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if char and not ESPObjects[player] then
        local bill = Instance.new("BillboardGui", char:FindFirstChild("Head"))
        bill.Size = UDim2.new(0,100,0,50)
        bill.Adornee = char:FindFirstChild("Head")
        bill.AlwaysOnTop = true
        local text = Instance.new("TextLabel", bill)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.TextColor3 = Color3.new(1,0,0)
        text.Text = player.Name.." [INIMIGO]"
        ESPObjects[player] = bill
    end
end

function RemoveESP(player)
    if ESPObjects[player] then
        ESPObjects[player]:Destroy()
        ESPObjects[player] = nil
    end
end

function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Team ~= LocalPlayer.Team and ESPOn then
            AddESP(player)
        else
            RemoveESP(player)
        end
    end
end

ESPBtn.MouseButton1Click:Connect(function()
    ESPOn = not ESPOn
    ESPBtn.Text = "ESP: " .. (ESPOn and "ON" or "OFF")
    UpdateESP()
end)

Players.PlayerAdded:Connect(UpdateESP)
Players.PlayerRemoving:Connect(UpdateESP)
RunService.RenderStepped:Connect(function()
    if ESPOn then UpdateESP() end
end)

-- AutoKill Functionality (Simples)
function KillEnemy(player)
    if player.Character and player.Team ~= LocalPlayer.Team then
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = 0 -- Mata instantaneamente
        end
    end
end

function AutoKill()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
            KillEnemy(player)
        end
    end
end

KillBtn.MouseButton1Click:Connect(function()
    KillOn = not KillOn
    KillBtn.Text = "AutoKill: " .. (KillOn and "ON" or "OFF")
end)

RunService.Stepped:Connect(function()
    if KillOn and Playing then
        AutoKill()
    end
end)

-- Só funciona em partidalocal Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Playing = false

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "TestESP_GUI"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 200)
Frame.Position = UDim2.new(0.5, -125, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "ESP & AutoKill"
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20

local CloseBtn = Instance.new("TextButton", Frame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(150,50,50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
end)

local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0,100,0,30)
OpenBtn.Position = UDim2.new(0.5, -50, 0.8, 0)
OpenBtn.Text = "Abrir GUI"
OpenBtn.BackgroundColor3 = Color3.fromRGB(50,150,50)
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Visible = false
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

Frame:GetPropertyChangedSignal("Visible"):Connect(function()
    OpenBtn.Visible = not Frame.Visible
end)

local ESPBtn = Instance.new("TextButton", Frame)
ESPBtn.Size = UDim2.new(0.8, 0, 0, 30)
ESPBtn.Position = UDim2.new(0.1, 0, 0, 40)
ESPBtn.Text = "ESP: OFF"
ESPBtn.BackgroundColor3 = Color3.fromRGB(50,50,150)
ESPBtn.TextColor3 = Color3.new(1,1,1)
local ESPOn = false

local KillBtn = Instance.new("TextButton", Frame)
KillBtn.Size = UDim2.new(0.8, 0, 0, 30)
KillBtn.Position = UDim2.new(0.1, 0, 0, 80)
KillBtn.Text = "AutoKill: OFF"
KillBtn.BackgroundColor3 = Color3.fromRGB(150,150,50)
KillBtn.TextColor3 = Color3.new(1,1,1)
local KillOn = false

-- ESP Functionality
local ESPObjects = {}

function AddESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if char and not ESPObjects[player] then
        local bill = Instance.new("BillboardGui", char:FindFirstChild("Head"))
        bill.Size = UDim2.new(0,100,0,50)
        bill.Adornee = char:FindFirstChild("Head")
        bill.AlwaysOnTop = true
        local text = Instance.new("TextLabel", bill)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.TextColor3 = Color3.new(1,0,0)
        text.Text = player.Name.." [INIMIGO]"
        ESPObjects[player] = bill
    end
end

function RemoveESP(player)
    if ESPObjects[player] then
        ESPObjects[player]:Destroy()
        ESPObjects[player] = nil
    end
end

function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Team ~= LocalPlayer.Team and ESPOn then
            AddESP(player)
        else
            RemoveESP(player)
        end
    end
end

ESPBtn.MouseButton1Click:Connect(function()
    ESPOn = not ESPOn
    ESPBtn.Text = "ESP: " .. (ESPOn and "ON" or "OFF")
    UpdateESP()
end)

Players.PlayerAdded:Connect(UpdateESP)
Players.PlayerRemoving:Connect(UpdateESP)
RunService.RenderStepped:Connect(function()
    if ESPOn then UpdateESP() end
end)

-- AutoKill Functionality (Simples)
function KillEnemy(player)
    if player.Character and player.Team ~= LocalPlayer.Team then
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = 0 -- Mata instantaneamente
        end
    end
end

function AutoKill()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
            KillEnemy(player)
        end
    end
end

KillBtn.MouseButton1Click:Connect(function()
    KillOn = not KillOn
    KillBtn.Text = "AutoKill: " .. (KillOn and "ON" or "OFF")
end)

RunService.Stepped:Connect(function()
    if KillOn and Playing then
        AutoKill()
    end
end)

-- Só funciona em partida
local function CheckMatch()
    -- Exemplo: Suponha que existe uma variável ou função que indica se está em partida
    -- Troque 'gameInProgress' pelo seu sistema!
    Playing = workspace:FindFirstChild("MatchInProgress") ~= nil
end

workspace.ChildAdded:Connect(CheckMatch)
workspace.ChildRemoved:Connect(CheckMatch)
CheckMatch()local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Playing = false

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "TestESP_GUI"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 200)
Frame.Position = UDim2.new(0.5, -125, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "ESP & AutoKill"
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20

local CloseBtn = Instance.new("TextButton", Frame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(150,50,50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
end)

local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0,100,0,30)
OpenBtn.Position = UDim2.new(0.5, -50, 0.8, 0)
OpenBtn.Text = "Abrir GUI"
OpenBtn.BackgroundColor3 = Color3.fromRGB(50,150,50)
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Visible = false
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

Frame:GetPropertyChangedSignal("Visible"):Connect(function()
    OpenBtn.Visible = not Frame.Visible
end)

local ESPBtn = Instance.new("TextButton", Frame)
ESPBtn.Size = UDim2.new(0.8, 0, 0, 30)
ESPBtn.Position = UDim2.new(0.1, 0, 0, 40)
ESPBtn.Text = "ESP: OFF"
ESPBtn.BackgroundColor3 = Color3.fromRGB(50,50,150)
ESPBtn.TextColor3 = Color3.new(1,1,1)
local ESPOn = false

local KillBtn = Instance.new("TextButton", Frame)
KillBtn.Size = UDim2.new(0.8, 0, 0, 30)
KillBtn.Position = UDim2.new(0.1, 0, 0, 80)
KillBtn.Text = "AutoKill: OFF"
KillBtn.BackgroundColor3 = Color3.fromRGB(150,150,50)
KillBtn.TextColor3 = Color3.new(1,1,1)
local KillOn = false

-- ESP Functionality
local ESPObjects = {}

function AddESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if char and not ESPObjects[player] then
        local bill = Instance.new("BillboardGui", char:FindFirstChild("Head"))
        bill.Size = UDim2.new(0,100,0,50)
        bill.Adornee = char:FindFirstChild("Head")
        bill.AlwaysOnTop = true
        local text = Instance.new("TextLabel", bill)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.TextColor3 = Color3.new(1,0,0)
        text.Text = player.Name.." [INIMIGO]"
        ESPObjects[player] = bill
    end
end

function RemoveESP(player)
    if ESPObjects[player] then
        ESPObjects[player]:Destroy()
        ESPObjects[player] = nil
    end
end

function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Team ~= LocalPlayer.Team and ESPOn then
            AddESP(player)
        else
            RemoveESP(player)
        end
    end
end

ESPBtn.MouseButton1Click:Connect(function()
    ESPOn = not ESPOn
    ESPBtn.Text = "ESP: " .. (ESPOn and "ON" or "OFF")
    UpdateESP()
end)

Players.PlayerAdded:Connect(UpdateESP)
Players.PlayerRemoving:Connect(UpdateESP)
RunService.RenderStepped:Connect(function()
    if ESPOn then UpdateESP() end
end)

-- AutoKill Functionality (Simples)
function KillEnemy(player)
    if player.Character and player.Team ~= LocalPlayer.Team then
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = 0 -- Mata instantaneamente
        endlocal Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Playing = false

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "TestESP_GUI"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 200)
Frame.Position = UDim2.new(0.5, -125, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "ESP & AutoKill"
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20

local CloseBtn = Instance.new("TextButton", Frame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(150,50,50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
end)

local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0,100,0,30)
OpenBtn.Position = UDim2.new(0.5, -50, 0.8, 0)
OpenBtn.Text = "Abrir GUI"
OpenBtn.BackgroundColor3 = Color3.fromRGB(50,150,50)
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Visible = false
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

Frame:GetPropertyChangedSignal("Visible"):Connect(function()
    OpenBtn.Visible = not Frame.Visible
end)

local ESPBtn = Instance.new("TextButton", Frame)
ESPBtn.Size = UDim2.new(0.8, 0, 0, 30)
ESPBtn.Position = UDim2.new(0.1, 0, 0, 40)
ESPBtn.Text = "ESP: OFF"
ESPBtn.BackgroundColor3 = Color3.fromRGB(50,50,150)
ESPBtn.TextColor3 = Color3.new(1,1,1)
local ESPOn = false

local KillBtn = Instance.new("TextButton", Frame)
KillBtn.Size = UDim2.new(0.8, 0, 0, 30)
KillBtn.Position = UDim2.new(0.1, 0, 0, 80)
KillBtn.Text = "AutoKill: OFF"
KillBtn.BackgroundColor3 = Color3.fromRGB(150,150,50)
KillBtn.TextColor3 = Color3.new(1,1,1)
local KillOn = false

-- ESP Functionality
local ESPObjects = {}

function AddESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if char and not ESPObjects[player] then
        local bill = Instance.new("BillboardGui", char:FindFirstChild("Head"))
        bill.Size = UDim2.new(0,100,0,50)
        bill.Adornee = char:FindFirstChild("Head")
        bill.AlwaysOnTop = true
        local text = Instance.new("TextLabel", bill)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.TextColor3 = Color3.new(1,0,0)
        text.Text = player.Name.." [INIMIGO]"
        ESPObjects[player] = bill
    end
end

function RemoveESP(player)
    if ESPObjects[player] then
        ESPObjects[player]:Destroy()
        ESPObjects[player] = nil
    end
end

function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Team ~= LocalPlayer.Team and ESPOn then
            AddESP(player)
        else
            RemoveESP(player)
        end
    end
end

ESPBtn.MouseButton1Click:Connect(function()
    ESPOn = not ESPOn
    ESPBtn.Text = "ESP: " .. (ESPOn and "ON" or "OFF")
    UpdateESP()
end)

Players.PlayerAdded:Connect(UpdateESP)
Players.PlayerRemoving:Connect(UpdateESP)
RunService.RenderStepped:Connect(function()
    if ESPOn then UpdateESP() end
end)

-- AutoKill Functionality (Simples)
function KillEnemy(player)
    if player.Character and player.Team ~= LocalPlayer.Team then
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = 0 -- Mata instantaneamente
        end
    end
end

function AutoKill()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
            KillEnemy(player)
        end
    end
end

KillBtn.MouseButton1Click:Connect(function()
    KillOn = not KillOn
    KillBtn.Text = "AutoKill: " .. (KillOn and "ON" or "OFF")
end)

RunService.Stepped:Connect(function()
    if KillOn and Playing then
        AutoKill()local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Playing = false

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "TestESP_GUI"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 200)
Frame.Position = UDim2.new(0.5, -125, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "ESP & AutoKill"
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.new(1,1,1)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 20

local CloseBtn = Instance.new("TextButton", Frame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(150,50,50)
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
end)

local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0,100,0,30)
OpenBtn.Position = UDim2.new(0.5, -50, 0.8, 0)
OpenBtn.Text = "Abrir GUI"
OpenBtn.BackgroundColor3 = Color3.fromRGB(50,150,50)
OpenBtn.TextColor3 = Color3.new(1,1,1)
OpenBtn.Visible = false
OpenBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenBtn.Visible = false
end)

Frame:GetPropertyChangedSignal("Visible"):Connect(function()
    OpenBtn.Visible = not Frame.Visible
end)

local ESPBtn = Instance.new("TextButton", Frame)
ESPBtn.Size = UDim2.new(0.8, 0, 0, 30)
ESPBtn.Position = UDim2.new(0.1, 0, 0, 40)
ESPBtn.Text = "ESP: OFF"
ESPBtn.BackgroundColor3 = Color3.fromRGB(50,50,150)
ESPBtn.TextColor3 = Color3.new(1,1,1)
local ESPOn = false

local KillBtn = Instance.new("TextButton", Frame)
KillBtn.Size = UDim2.new(0.8, 0, 0, 30)
KillBtn.Position = UDim2.new(0.1, 0, 0, 80)
KillBtn.Text = "AutoKill: OFF"
KillBtn.BackgroundColor3 = Color3.fromRGB(150,150,50)
KillBtn.TextColor3 = Color3.new(1,1,1)
local KillOn = false

-- ESP Functionality
local ESPObjects = {}

function AddESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if char and not ESPObjects[player] then
        local bill = Instance.new("BillboardGui", char:FindFirstChild("Head"))
        bill.Size = UDim2.new(0,100,0,50)
        bill.Adornee = char:FindFirstChild("Head")
        bill.AlwaysOnTop = true
        local text = Instance.new("TextLabel", bill)
        text.Size = UDim2.new(1,0,1,0)
        text.BackgroundTransparency = 1
        text.TextColor3 = Color3.new(1,0,0)
        text.Text = player.Name.." [INIMIGO]"
        ESPObjects[player] = bill
    end
end

function RemoveESP(player)
    if ESPObjects[player] then
        ESPObjects[player]:Destroy()
        ESPObjects[player] = nil
    end
end

function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Team ~= LocalPlayer.Team and ESPOn then
            AddESP(player)
        else
            RemoveESP(player)
        end
    end
end

ESPBtn.MouseButton1Click:Connect(function()
    ESPOn = not ESPOn
    ESPBtn.Text = "ESP: " .. (ESPOn and "ON" or "OFF")
    UpdateESP()
end)

Players.PlayerAdded:Connect(UpdateESP)
Players.PlayerRemoving:Connect(UpdateESP)
RunService.RenderStepped:Connect(function()
    if ESPOn then UpdateESP() end
end)

-- AutoKill Functionality (Simples)
function KillEnemy(player)
    if player.Character and player.Team ~= LocalPlayer.Team then
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = 0 -- Mata instantaneamente
        end
    end
end

function AutoKill()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
            KillEnemy(player)
        end
    end
end

KillBtn.MouseButton1Click:Connect(function()
    KillOn = not KillOn
    KillBtn.Text = "AutoKill: " .. (KillOn and "ON" or "OFF")
end)

RunService.Stepped:Connect(function()
    if KillOn and Playing then
        AutoKill()
    end
end)

-- Só funciona em partida
local function CheckMatch()
    -- Exemplo: Suponha que existe uma variável ou função que indica se está em partida
    -- Troque 'gameInProgress' pelo seu sistema!
    Playing = workspace:FindFirstChild("MatchInProgress") ~= nil
end

workspace.ChildAdded:Connect(CheckMatch)
workspace.ChildRemoved:Connect(CheckMatch)
CheckMatch()
    end
end)

-- Só funciona em partida
local function CheckMatch()
    -- Exemplo: Suponha que existe uma variável ou função que indica se está em partida
    -- Troque 'gameInProgress' pelo seu sistema!
    Playing = workspace:FindFirstChild("MatchInProgress") ~= nil
end

workspace.ChildAdded:Connect(CheckMatch)
workspace.ChildRemoved:Connect(CheckMatch)
CheckMatch()
    end
end

function AutoKill()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
            KillEnemy(player)
        end
    end
end

KillBtn.MouseButton1Click:Connect(function()
    KillOn = not KillOn
    KillBtn.Text = "AutoKill: " .. (KillOn and "ON" or "OFF")
end)

RunService.Stepped:Connect(function()
    if KillOn and Playing then
        AutoKill()
    end
end)

-- Só funciona em partida
local function CheckMatch()
    -- Exemplo: Suponha que existe uma variável ou função que indica se está em partida
    -- Troque 'gameInProgress' pelo seu sistema!
    Playing = workspace:FindFirstChild("MatchInProgress") ~= nil
end

workspace.ChildAdded:Connect(CheckMatch)
workspace.ChildRemoved:Connect(CheckMatch)
CheckMatch()
local function CheckMatch()
    -- Exemplo: Suponha que existe uma variável ou função que indica se está em partida
    -- Troque 'gameInProgress' pelo seu sistema!
    Playing = workspace:FindFirstChild("MatchInProgress") ~= nil
end

workspace.ChildAdded:Connect(CheckMatch)
workspace.ChildRemoved:Connect(CheckMatch)
CheckMatch()
