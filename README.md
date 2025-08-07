-- Roblox Speed Booster Script (coloque como LocalScript em StarterPlayerScripts)

local Players = game:GetService("Players")
local StarterGui = game:GetService("StarterGui")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

local boostTime = 5         -- duração do boost em segundos
local boostSpeed = 50       -- velocidade durante o boost
local normalSpeed = 16      -- velocidade padrão

-- Função para aplicar o boost
local function applyBoost()
    if character and character:FindFirstChildOfClass("Humanoid") then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        humanoid.WalkSpeed = boostSpeed
        wait(boostTime)
        humanoid.WalkSpeed = normalSpeed
    end
end

-- Criar o botão na tela
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SpeedBoosterGui"
screenGui.Parent = player:WaitForChild("PlayerGui")

local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 160, 0, 50)
button.Position = UDim2.new(0.5, -80, 0.8, 0)
button.Text = "Turbo de Velocidade!"
button.BackgroundColor3 = Color3.fromRGB(52, 152, 219)
button.TextColor3 = Color3.fromRGB(255,255,255)
button.Font = Enum.Font.SourceSansBold
button.TextSize = 24
button.Parent = screenGui

local boosting = false

button.MouseButton1Click:Connect(function()
    if not boosting then
        boosting = true
        button.Text = "Turbo ativado!"
        applyBoost()
        button.Text = "Turbo de Velocidade!"
        boosting = false
    end
end)
