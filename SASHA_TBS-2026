--[[
    SASHA SCRIPT TSB - DARK GLASS EDITION (v11.0)
    Intro Cinematic 6s + Dark Glass Neón RGB + Full Combat Suite
    Compatible con Delta Mobile
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- Limpieza de ejecuciones previas
if CoreGui:FindFirstChild("SashaTSB_DarkGlass") then
    CoreGui.SashaTSB_DarkGlass:Destroy()
end

local SashaInstance = {
    Connections = {},
    Tweens = {},
    GUI = nil,
    ESPList = {}
}

local function FullCleanup()
    for _, conn in ipairs(SashaInstance.Connections) do
        if conn and conn.Connected then conn:Disconnect() end
    end
    for _, tween in ipairs(SashaInstance.Tweens) do
        if tween then tween:Cancel() end
    end
    for _, guiObj in pairs(SashaInstance.ESPList) do
        if guiObj then guiObj:Destroy() end
    end
    if SashaInstance.GUI then
        SashaInstance.GUI:Destroy()
    end
    SashaInstance = nil
end

-- ==========================================
-- ANTICHEAT BYPASS (METATABLE INTERCEPT)
-- ==========================================
pcall(function()
    local rawMetatable = getrawmetatable(game)
    local oldNamecall = rawMetatable.__namecall
    local oldIndex = rawMetatable.__index
    setreadonly(rawMetatable, false)

    rawMetatable.__namecall = newcclosure(function(self, ...)
        local method = getnamecallmethod()
        if not checkcaller() and (method == "FireServer" or method == "InvokeServer") then
            local remoteName = tostring(self)
            if string.find(remoteName:lower(), "cheat") or string.find(remoteName:lower(), "ban") or string.find(remoteName:lower(), "detect") then
                return nil
            end
        end
        return oldNamecall(self, ...)
    end)

    rawMetatable.__index = newcclosure(function(self, index)
        if not checkcaller() and self:IsA("Humanoid") then
            if index == "WalkSpeed" then return 16 end
            if index == "JumpPower" then return 50 end
        end
        return oldIndex(self, index)
    end)

    setreadonly(rawMetatable, true)
end)

-- Utilidad Gradient RGB
local function ApplyGradientRGB(parentObject)
    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 90)),
        ColorSequenceKeypoint.new(0.2, Color3.fromRGB(255, 110, 0)),
        ColorSequenceKeypoint.new(0.4, Color3.fromRGB(0, 255, 180)),
        ColorSequenceKeypoint.new(0.6, Color3.fromRGB(0, 180, 255)),
        ColorSequenceKeypoint.new(0.8, Color3.fromRGB(210, 0, 255)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 0, 90))
    })
    gradient.Parent = parentObject

    local tween = TweenService:Create(gradient, TweenInfo.new(2.5, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1), {Rotation = 360})
    tween:Play()
    table.insert(SashaInstance.Tweens, tween)
end

-- Base ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SashaTSB_DarkGlass"
ScreenGui.ResetOnSpawn = false
pcall(function() ScreenGui.Parent = CoreGui end)
if not ScreenGui.Parent then ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui") end
SashaInstance.GUI = ScreenGui

-- ==========================================
-- PANTALLA NEGRA DE CARGA (INTRO 6 SEGUNDOS)
-- ==========================================
local IntroFrame = Instance.new("Frame")
IntroFrame.Size = UDim2.new(1, 0, 1, 0)
IntroFrame.BackgroundColor3 = Color3.fromRGB(5, 5, 8)
IntroFrame.BackgroundTransparency = 0
IntroFrame.ZIndex = 100
IntroFrame.Parent = ScreenGui

local IntroStroke = Instance.new("UIStroke")
IntroStroke.Thickness = 4
IntroStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
IntroStroke.Parent = IntroFrame
ApplyGradientRGB(IntroStroke)

local MainTitle = Instance.new("TextLabel")
MainTitle.Size = UDim2.new(1, 0, 0, 50)
MainTitle.Position = UDim2.new(0, 0, 0.38, 0)
MainTitle.Text = "SASHA SCRIPT TSB"
MainTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
MainTitle.Font = Enum.Font.GothamBold
MainTitle.TextSize = 28
MainTitle.TextTransparency = 1
MainTitle.BackgroundTransparency = 1
MainTitle.ZIndex = 101
MainTitle.Parent = IntroFrame

local SubTitle = Instance.new("TextLabel")
SubTitle.Size = UDim2.new(1, 0, 0, 30)
SubTitle.Position = UDim2.new(0, 0, 0.46, 0)
SubTitle.Text = "by sasha script & gemini ai"
SubTitle.TextColor3 = Color3.fromRGB(200, 200, 200)
SubTitle.Font = Enum.Font.GothamMedium
SubTitle.TextSize = 14
SubTitle.TextTransparency = 1
SubTitle.BackgroundTransparency = 1
SubTitle.ZIndex = 101
SubTitle.Parent = IntroFrame
ApplyGradientRGB(SubTitle)

-- Barrita Neón
local BarBackground = Instance.new("Frame")
BarBackground.Size = UDim2.new(0.6, 0, 0, 6)
BarBackground.Position = UDim2.new(0.2, 0, 0.58, 0)
BarBackground.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
BarBackground.BorderSizePixel = 0
BarBackground.ZIndex = 101
BarBackground.Parent = IntroFrame
Instance.new("UICorner", BarBackground).CornerRadius = UDim.new(1, 0)

local BarFill = Instance.new("Frame")
BarFill.Size = UDim2.new(0, 0, 1, 0)
BarFill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
BarFill.BorderSizePixel = 0
BarFill.ZIndex = 102
BarFill.Parent = BarBackground
Instance.new("UICorner", BarFill).CornerRadius = UDim.new(1, 0)
ApplyGradientRGB(BarFill)

task.spawn(function()
    TweenService:Create(MainTitle, TweenInfo.new(1.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {TextTransparency = 0}):Play()
    task.wait(0.5)
    TweenService:Create(SubTitle, TweenInfo.new(1.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {TextTransparency = 0}):Play()
    
    local barTween = TweenService:Create(BarFill, TweenInfo.new(4.3, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut), {Size = UDim2.new(1, 0, 1, 0)})
    barTween:Play()
    barTween.Completed:Wait()

    local fadeOut = TweenService:Create(IntroFrame, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundTransparency = 1})
    TweenService:Create(MainTitle, TweenInfo.new(0.6), {TextTransparency = 1}):Play()
    TweenService:Create(SubTitle, TweenInfo.new(0.6), {TextTransparency = 1}):Play()
    TweenService:Create(BarBackground, TweenInfo.new(0.6), {BackgroundTransparency = 1}):Play()
    TweenService:Create(BarFill, TweenInfo.new(0.6), {BackgroundTransparency = 1}):Play()
    
    fadeOut:Play()
    fadeOut.Completed:Wait()
    IntroFrame:Destroy()
end)

-- ==========================================
-- UI DARK GLASS SYSTEM
-- ==========================================

-- Bolita Minimizable "S"
local MiniBall = Instance.new("Frame")
MiniBall.Size = UDim2.new(0, 58, 0, 58)
MiniBall.Position = UDim2.new(0.05, 0, 0.25, 0)
MiniBall.BackgroundColor3 = Color3.fromRGB(10, 10, 15)
MiniBall.BackgroundTransparency = 0.15
MiniBall.Visible = false
MiniBall.Active = true
MiniBall.Parent = ScreenGui

Instance.new("UICorner", MiniBall).CornerRadius = UDim.new(1, 0)

local BallStroke = Instance.new("UIStroke")
BallStroke.Thickness = 3
BallStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
BallStroke.Parent = MiniBall
ApplyGradientRGB(BallStroke)

local BallLabel = Instance.new("TextLabel")
BallLabel.Size = UDim2.new(1, 0, 1, 0)
BallLabel.Text = "S"
BallLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
BallLabel.Font = Enum.Font.GothamBold
BallLabel.TextSize = 32
BallLabel.BackgroundTransparency = 1
BallLabel.Parent = MiniBall
ApplyGradientRGB(BallLabel)

-- Panel Principal Dark Glass
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 250, 0, 400)
MainFrame.Position = UDim2.new(0.5, -125, 0.5, -200)
MainFrame.BackgroundColor3 = Color3.fromRGB(8, 8, 12)
MainFrame.BackgroundTransparency = 0.15
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 14)

local MainStroke = Instance.new("UIStroke")
MainStroke.Thickness = 2.5
MainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
MainStroke.Parent = MainFrame
ApplyGradientRGB(MainStroke)

-- TopBar
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 42)
TopBar.BackgroundTransparency = 1
TopBar.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0.68, 0, 1, 0)
Title.Position = UDim2.new(0.06, 0, 0, 0)
Title.Text = "SASHA DARK GLASS"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 13
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.BackgroundTransparency = 1
Title.Parent = TopBar
ApplyGradientRGB(Title)

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 26, 0, 26)
MinBtn.Position = UDim2.new(0.72, 0, 0.2, 0)
MinBtn.Text = "_"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.Parent = TopBar
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 6)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 26, 0, 26)
CloseBtn.Position = UDim2.new(0.85, 0, 0.2, 0)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.BackgroundColor3 = Color3.fromRGB(220, 30, 60)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = TopBar
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 6)

-- Scroll Container
local Container = Instance.new("ScrollingFrame")
Container.Size = UDim2.new(1, -14, 1, -50)
Container.Position = UDim2.new(0, 7, 0, 45)
Container.BackgroundTransparency = 1
Container.ScrollBarThickness = 2
Container.CanvasSize = UDim2.new(0, 0, 0, 520)
Container.Parent = MainFrame

local UIList = Instance.new("UIListLayout")
UIList.Padding = UDim.new(0, 6)
UIList.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIList.Parent = Container

-- Arrastre táctil
local function MakeTouchDraggable(guiObj)
    local dragging, dragStart, startPos
    local c1 = guiObj.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = guiObj.Position
        end
    end)
    local c2 = UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
            local delta = input.Position - dragStart
            guiObj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    local c3 = UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    table.insert(SashaInstance.Connections, c1)
    table.insert(SashaInstance.Connections, c2)
    table.insert(SashaInstance.Connections, c3)
end

MakeTouchDraggable(MainFrame)
MakeTouchDraggable(MiniBall)

-- Animaciones
local isMin = false
MinBtn.MouseButton1Click:Connect(function()
    isMin = true
    TweenService:Create(MainFrame, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(0, 0, 0, 0)}):Play()
    task.wait(0.2)
    MainFrame.Visible = false
    MainFrame.Size = UDim2.new(0, 250, 0, 400)
    MiniBall.Visible = true
end)

MiniBall.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
        if isMin then
            isMin = false
            MiniBall.Visible = false
            MainFrame.Size = UDim2.new(0, 0, 0, 0)
            MainFrame.Visible = true
            TweenService:Create(MainFrame, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 250, 0, 400)}):Play()
        end
    end
end)

CloseBtn.MouseButton1Click:Connect(FullCleanup)

-- ==========================================
-- FUNCIONES COMBINADAS Y COMPLETAS
-- ==========================================
local State = {
    Speed = false,
    AutoTech = false,
    CamLock = false,
    Hitbox = false,
    ReachBoost = false,
    InfJump = false,
    AutoBlock = false,
    UltESP = false
}

local TargetLock = nil

local function GetClosestEnemy()
    local closest, distance = nil, math.huge
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local mag = (p.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
            if mag < distance then
                distance = mag
                closest = p
            end
        end
    end
    return closest
end

local function AddToggleBtn(text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.98, 0, 0, 35)
    btn.BackgroundColor3 = Color3.fromRGB(15, 15, 22)
    btn.BackgroundTransparency = 0.2
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(180, 180, 190)
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 11
    btn.Parent = Container
    
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    local btnStroke = Instance.new("UIStroke")
    btnStroke.Thickness = 1
    btnStroke.Color = Color3.fromRGB(35, 35, 50)
    btnStroke.Parent = btn

    btn.MouseButton1Click:Connect(function()
        callback(btn)
    end)
end

-- 1. Velocity Bypass
AddToggleBtn("CFrame Speed (Bypass): OFF", function(btn)
    State.Speed = not State.Speed
    btn.Text = "CFrame Speed: " .. (State.Speed and "ON" or "OFF")
    btn.TextColor3 = State.Speed and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local speedConn = RunService.RenderStepped:Connect(function(delta)
    if State.Speed and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LocalPlayer.Character.HumanoidRootPart
        local hum = LocalPlayer.Character:FindFirstChild("Humanoid")
        if hum and hum.MoveDirection.Magnitude > 0 then
            hrp.CFrame = hrp.CFrame + (hum.MoveDirection * 38 * delta)
        end
    end
end)
table.insert(SashaInstance.Connections, speedConn)

-- 2. Anti-Stun / Quick Anti-Ragdoll
AddToggleBtn("God Anti-Stun: OFF", function(btn)
    State.AutoTech = not State.AutoTech
    btn.Text = "God Anti-Stun: " .. (State.AutoTech and "ON" or "OFF")
    btn.TextColor3 = State.AutoTech and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local techConn = RunService.Heartbeat:Connect(function()
    if State.AutoTech and LocalPlayer.Character then
        local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if hum and (hum:GetState() == Enum.HumanoidStateType.Physics or hum:GetState() == Enum.HumanoidStateType.Ragdoll) then
            hum:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
    end
end)
table.insert(SashaInstance.Connections, techConn)

-- 3. CamLock Predator
AddToggleBtn("CamLock Predator: OFF", function(btn)
    State.CamLock = not State.CamLock
    if State.CamLock then
        TargetLock = GetClosestEnemy()
        btn.Text = TargetLock and ("Predator: " .. string.sub(TargetLock.Name, 1, 9)) or "Sin Objetivo"
    else
        TargetLock = nil
        btn.Text = "CamLock Predator: OFF"
    end
    btn.TextColor3 = State.CamLock and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local lockConn = RunService.RenderStepped:Connect(function()
    if State.CamLock and TargetLock and TargetLock.Character and TargetLock.Character:FindFirstChild("HumanoidRootPart") then
        Camera.CFrame = CFrame.new(Camera.CFrame.Position, TargetLock.Character.HumanoidRootPart.Position + Vector3.new(0, 1.5, 0))
    end
end)
table.insert(SashaInstance.Connections, lockConn)

-- 4. M1 Reach Boost
AddToggleBtn("M1 Reach Boost: OFF", function(btn)
    State.ReachBoost = not State.ReachBoost
    btn.Text = "M1 Reach Boost: " .. (State.ReachBoost and "ON" or "OFF")
    btn.TextColor3 = State.ReachBoost and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local reachConn = RunService.RenderStepped:Connect(function()
    if State.ReachBoost and LocalPlayer.Character then
        local target = TargetLock or GetClosestEnemy()
        if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
            local myHRP = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            local tHRP = target.Character.HumanoidRootPart
            local distance = (myHRP.Position - tHRP.Position).Magnitude
            
            if distance <= 15 and distance > 3 then
                myHRP.CFrame = CFrame.new(myHRP.Position, Vector3.new(tHRP.Position.X, myHRP.Position.Y, tHRP.Position.Z))
            end
        end
    end
end)
table.insert(SashaInstance.Connections, reachConn)

-- 5. Hitbox Expander
AddToggleBtn("Hitbox Expander: OFF", function(btn)
    State.Hitbox = not State.Hitbox
    btn.Text = "Hitbox Expander: " .. (State.Hitbox and "ON" or "OFF")
    btn.TextColor3 = State.Hitbox and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)

    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            if State.Hitbox then
                p.Character.HumanoidRootPart.Size = Vector3.new(12, 12, 12)
                p.Character.HumanoidRootPart.Transparency = 0.75
                p.Character.HumanoidRootPart.BrickColor = BrickColor.new("Crimson")
                p.Character.HumanoidRootPart.CanCollide = false
            else
                p.Character.HumanoidRootPart.Size = Vector3.new(2, 2, 1)
                p.Character.HumanoidRootPart.Transparency = 1
            end
        end
    end
end)

-- 6. Infinite Jump
AddToggleBtn("Infinite Jump: OFF", function(btn)
    State.InfJump = not State.InfJump
    btn.Text = "Infinite Jump: " .. (State.InfJump and "ON" or "OFF")
    btn.TextColor3 = State.InfJump and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local jumpConn = UserInputService.JumpRequest:Connect(function()
    if State.InfJump and LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
        LocalPlayer.Character:FindFirstChildOfClass("Humanoid"):ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)
table.insert(SashaInstance.Connections, jumpConn)

-- 7. Auto-Block Impact
AddToggleBtn("Auto-Block Impact: OFF", function(btn)
    State.AutoBlock = not State.AutoBlock
    btn.Text = "Auto-Block Impact: " .. (State.AutoBlock and "ON" or "OFF")
    btn.TextColor3 = State.AutoBlock and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)
end)

local blockConn = RunService.RenderStepped:Connect(function()
    if State.AutoBlock and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local myPos = LocalPlayer.Character.HumanoidRootPart.Position
        for _, enemy in pairs(Players:GetPlayers()) do
            if enemy ~= LocalPlayer and enemy.Character and enemy.Character:FindFirstChild("HumanoidRootPart") then
                local enemyHRP = enemy.Character.HumanoidRootPart
                local dist = (myPos - enemyHRP.Position).Magnitude
                if dist <= 12 then
                    local hum = enemy.Character:FindFirstChildOfClass("Humanoid")
                    if hum then
                        local anims = hum:GetPlayingAnimationTracks()
                        for _, track in ipairs(anims) do
                            if track.IsPlaying and track.TimePosition < 0.3 then
                                local char = LocalPlayer.Character
                                local blockFolder = char:FindFirstChild("Block") or char:FindFirstChild("Guard")
                                if not blockFolder then
                                    pcall(function()
                                        game:GetService("VirtualInputManager"):SendKeyEvent(true, Enum.KeyCode.F, false, game)
                                        task.wait(0.2)
                                        game:GetService("VirtualInputManager"):SendKeyEvent(false, Enum.KeyCode.F, false, game)
                                    end)
                                end
                                break
                            end
                        end
                    end
                end
            end
        end
    end
end)
table.insert(SashaInstance.Connections, blockConn)

-- 8. Ultimate Tracker (ESP)
local function ClearESP()
    for _, gui in pairs(SashaInstance.ESPList) do
        if gui then gui:Destroy() end
    end
    SashaInstance.ESPList = {}
end

AddToggleBtn("Ult Tracker (ESP): OFF", function(btn)
    State.UltESP = not State.UltESP
    btn.Text = "Ult Tracker (ESP): " .. (State.UltESP and "ON" or "OFF")
    btn.TextColor3 = State.UltESP and Color3.fromRGB(0, 255, 180) or Color3.fromRGB(180, 180, 190)

    if not State.UltESP then
        ClearESP()
    end
end)

local espConn = RunService.RenderStepped:Connect(function()
    if State.UltESP then
        for _, enemy in pairs(Players:GetPlayers()) do
            if enemy ~= LocalPlayer and enemy.Character and enemy.Character:FindFirstChild("Head") then
                local head = enemy.Character.Head
                local bbGui = head:FindFirstChild("SashaUltESP")
                
                if not bbGui then
                    bbGui = Instance.new("BillboardGui")
                    bbGui.Name = "SashaUltESP"
                    bbGui.Size = UDim2.new(0, 100, 0, 30)
                    bbGui.StudsOffset = Vector3.new(0, 2.5, 0)
                    bbGui.AlwaysOnTop = true
                    bbGui.Parent = head

                    local txt = Instance.new("TextLabel")
                    txt.Name = "Label"
                    txt.Size = UDim2.new(1, 0, 1, 0)
                    txt.BackgroundTransparency = 1
                    txt.Font = Enum.Font.GothamBold
                    txt.TextSize = 12
                    txt.TextColor3 = Color3.fromRGB(0, 255, 180)
                    txt.Text = enemy.Name
                    txt.Parent = bbGui

                    table.insert(SashaInstance.ESPList, bbGui)
                end

                local label = bbGui:FindFirstChild("Label")
                if label then
                    local ultVal = enemy:FindFirstChild("Ultimate") or enemy:FindFirstChild("Awakening") or enemy.Character:FindFirstChild("Ultimate")
                    local isUltReady = false
                    
                    if ultVal and ultVal:IsA("ValueBase") and ultVal.Value >= 100 then
                        isUltReady = true
                    end

                    if isUltReady then
                        label.Text = enemy.Name .. " [ULT READY!]"
                        label.TextColor3 = Color3.fromRGB(255, 30, 60)
                    else
                        label.Text = enemy.Name
                        label.TextColor3 = Color3.fromRGB(0, 255, 180)
                    end
                end
            end
        end
    end
end)
table.insert(SashaInstance.Connections, espConn)
