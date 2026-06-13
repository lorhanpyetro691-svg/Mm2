
-- lrhn hub | Edição Interface Gráfica (GUI) Nativa para Delta Mobile
repeat task.wait() until game:IsLoaded()

local Players = game:GetService("Players")
local Debris = game:GetService("Debris")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

-- Estados iniciais das flags
local flags = { esp = false, safe = false, invis = false, god = false, fling = false, antifling = false, flyNearest = false, autowin = false }
local lastPos = nil
local platform = nil

-- Notificação Inicial de Sucesso
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "lrhn hub Ativado!",
    Text = "Interface carregada com sucesso!",
    Duration = 5
})

-- Função auxiliar para buscar o jogador mais próximo
local function getNearestPlayer()
    local closestPlayer = nil
    local shortestDistance = math.huge
    local myChar = player.Character
    if myChar and myChar:FindFirstChild("HumanoidRootPart") then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                local dist = (myChar.HumanoidRootPart.Position - p.Character.HumanoidRootPart.Position).Magnitude
                if dist < shortestDistance then
                    shortestDistance = dist
                    closestPlayer = p
                end
            end
        end
    end
    return closestPlayer
end

-- Funções auxiliares para Invisibilidade e God Mode
local function applyInvis(char)
    if flags.invis and char then
        task.wait(0.5)
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then part.Transparency = 1 end
        end
    end
end

local function applyGod(char)
    if flags.god and char and char:FindFirstChild("Humanoid") then
        char.Humanoid.MaxHealth = math.huge
        char.Humanoid.Health = math.huge
    end
end

-- ========================================================
-- CRIAÇÃO DA INTERFACE GRÁFICA (GUI) - ESTILO MOBILE
-- ========================================================

if CoreGui:FindFirstChild("lrhn_Hub_GUI") then
    CoreGui.lrhn_Hub_GUI:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "lrhn_Hub_GUI"
ScreenGui.ResetOnSpawn = false
pcall(function() ScreenGui.Parent = CoreGui end)
if not ScreenGui.Parent then ScreenGui.Parent = player:WaitForChild("PlayerGui") end

-- Botão Flutuante para Abrir/Fechar Menu
local ToggleButton = Instance.new("TextButton")
ToggleButton.Name = "ToggleMenu"
ToggleButton.Size = UDim2.new(0, 60, 0, 60)
ToggleButton.Position = UDim2.new(0.05, 0, 0.15, 0)
ToggleButton.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
ToggleButton.Text = "lrhn"
ToggleButton.TextColor3 = Color3.fromRGB(255, 35, 75)
ToggleButton.TextSize = 16
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.Parent = ScreenGui

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 30)
ToggleCorner.Parent = ToggleButton

-- Sistema de Arrastar o Botão (Mobile)
local dragging, dragInput, dragStart, startPos
ToggleButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true; dragStart = input.Position; startPos = ToggleButton.Position
        input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
    end
end)
ToggleButton.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then dragInput = input end
end)
game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        ToggleButton.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- Painel Principal do Menu
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 260, 0, 340)
MainFrame.Position = UDim2.new(0.5, -130, 0.5, -170)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
MainFrame.Visible = false
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

-- Título do Menu
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, 0, 0, 40)
TitleLabel.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
TitleLabel.Text = "LRHN HUB - MENU"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 16
TitleLabel.Parent = MainFrame

-- Container com Barra de Rolagem
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(1, -20, 1, -50)
ScrollFrame.Position = UDim2.new(0, 10, 0, 45)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 390)
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.Parent = MainFrame

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 8)
ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
ListLayout.Parent = ScrollFrame

ToggleButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

-- Construtor Dinâmico de Botões
local function createCheatButton(text, flagName, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 40)
    btn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
    btn.Text = text .. " [OFF]"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 14
    btn.Parent = ScrollFrame

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = btn

    btn.MouseButton1Click:Connect(function()
        flags[flagName] = not flags[flagName]
        if flags[flagName] then
            TweenService:Create(btn, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(40, 180, 40)}):Play()
            btn.Text = text .. " [ON]"
        else
            TweenService:Create(btn, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(180, 40, 40)}):Play()
            btn.Text = text .. " [OFF]"
        end
        if callback then callback(flags[flagName]) end
    end)
end

-- ========================================================
-- ADICIONANDO E VINCULANDO TODOS OS BOTÕES DA GUI
-- ========================================================

createCheatButton("ESP Jogadores", "esp")

createCheatButton("Safe Zone", "safe", function(state)
    local char = player.Character
    if char and char:FindFirstChild("HumanoidRootPart") then
        local hrp = char.HumanoidRootPart
        if state then
            lastPos = hrp.CFrame
            platform = Instance.new("Part")
            platform.Size = Vector3.new(60, 1, 60)
            platform.CFrame = CFrame.new(0, 3500, 0)
            platform.Anchored = true
            platform.Color = Color3.fromRGB(255, 35, 75)
            platform.Parent = workspace
            task.wait(0.05)
            hrp.CFrame = CFrame.new(0, 3503, 0)
        else
            if platform then platform:Destroy() end
            if lastPos then hrp.CFrame = lastPos end
        end
    end
end)

createCheatButton("Invisibilidade", "invis", function(state)
    if state and player.Character then
        applyInvis(player.Character)
    elseif not state and player.Character then
        -- Restaura a visibilidade original caso desligue o botão
        for _, part in pairs(player.Character:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then part.Transparency = 0
            elseif part:IsA("Decal") then part.Transparency = 0 end
        end
    end
end)

createCheatButton("God Mode", "god", function(state)
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        if state then
            applyGod(player.Character)
        else
            player.Character.Humanoid.MaxHealth = 100
            player.Character.Humanoid.Health = 100
        end
    end
end)

createCheatButton("Fling Touch", "fling")
createCheatButton("Anti-Fling", "antifling")
createCheatButton("Fly Nearest", "flyNearest")
createCheatButton("Auto Win", "autowin")

-- ========================================================
-- SISTEMAS INTERNOS (RODANDO EM BACKGROUND)
-- ========================================================

-- 1. LOOP ESP JOGADORES
task.spawn(function()
    while task.wait(1) do
        if flags.esp then
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local hrp = p.Character.HumanoidRootPart
                    if not hrp:FindFirstChild("lrhn_ESP") then
                        local box = Instance.new("BoxHandleAdornment")
                        box.Name = "lrhn_ESP"
                        box.Size = Vector3.new(3.5, 5.5, 3.5)
                        box.AlwaysOnTop = true
                        box.ZIndex = 5
                        box.Adornee = hrp
                        box.Color3 = Color3.fromRGB(255, 35, 35)
                        box.Transparency = 0.5
                        box.Parent = hrp
                    end
                end
            end
        else
            for _, p in pairs(Players:GetPlayers()) do
                if p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character.HumanoidRootPart:FindFirstChild("lrhn_ESP") then
                    p.Character.HumanoidRootPart.lrhn_ESP:Destroy()
                end
            end
        end
    end
end)

-- 2 e 3. SISTEMA DE RESPONSIVIDADE DE PERSONAGEM (GOD E INVIS)
