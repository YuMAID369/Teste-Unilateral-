--====================================
-- CUBNIT V5 - VERSÃO INTEGRAL DEFINITIVA
-- Design Unificado - FIXED VERSION
--====================================

-- Proteção de múltiplas execuções
local CoreGui = game:GetService("CoreGui")
if CoreGui:FindFirstChild("CubnitV5GUI") then
    CoreGui:FindFirstChild("CubnitV5GUI"):Destroy()
    wait(0.5)
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Aguardar character
repeat wait() until LocalPlayer.Character
local Mouse = LocalPlayer:GetMouse()

-- Cores Temáticas
local ThemePurple = Color3.fromRGB(160, 32, 240)
local DarkBg = Color3.fromRGB(12, 12, 12)
local SecondaryBg = Color3.fromRGB(22, 22, 22)
local ButtonBg = Color3.fromRGB(35, 0, 65)

--====================================
-- REMOTES E FUNÇÕES DE SUPORTE
--====================================
local function GetRemote(name)
    local remote = ReplicatedStorage:FindFirstChild(name, true)
    return remote
end

local Remotes = {
    Wear = GetRemote("Wear"),
    ChangeCharacterBody = GetRemote("ChangeCharacterBody"),
    ChangeBodyColor = GetRemote("ChangeBodyColor")
}

local function GetFaceId(character)
    if not character then return nil end
    local head = character:FindFirstChild("Head")
    if head and head:FindFirstChild("face") then
        local texture = head.face.Texture
        local id = texture:match("%d+")
        return id
    end
    return nil
end

local antiSitEnabled = false
local antiSitLoop = nil
local Slots = {}
local selectedPlayerForSkin = nil

local function setSeatsEnabled(enabled)
    for _, seat in pairs(workspace:GetDescendants()) do
        if seat:IsA("Seat") or seat:IsA("VehicleSeat") then
            pcall(function()
                seat.Disabled = not enabled
            end)
        end
    end
end

local function startPreventLoop(hum)
    if antiSitLoop then
        antiSitLoop:Disconnect()
    end
    antiSitLoop = hum.StateChanged:Connect(function(_, newState)
        if antiSitEnabled and newState == Enum.HumanoidStateType.Seated then
            pcall(function()
                hum.Sit = false
                hum:ChangeState(Enum.HumanoidStateType.GettingUp)
            end)
        end
    end)
end

--====================================
-- FUNÇÃO DE ARRASTAR
--====================================
local function MakeDraggable(gui)
    local dragging = false
    local dragInput
    local dragStart
    local startPos

    local function update(input)
        if dragging then
            local delta = input.Position - dragStart
            gui.Position = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + delta.X,
                startPos.Y.Scale,
                startPos.Y.Offset + delta.Y
            )
        end
    end

    gui.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = gui.Position

            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    gui.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            update(input)
        end
    end)
end

--====================================
-- UI ROOT
--====================================
local Gui = Instance.new("ScreenGui")
Gui.Name = "CubnitV5GUI"
Gui.ResetOnSpawn = false
Gui.Parent = CoreGui

-- Botão de Abertura
local OpenButton = Instance.new("ImageButton")
OpenButton.Name = "OpenButton"
OpenButton.Size = UDim2.new(0, 80, 0, 80)
OpenButton.Position = UDim2.new(0.05, 0, 0.3, 0)
OpenButton.BackgroundTransparency = 1
OpenButton.Image = "rbxassetid://97255732156702"
OpenButton.ImageColor3 = ThemePurple
OpenButton.ZIndex = 100
OpenButton.Parent = Gui
MakeDraggable(OpenButton)

-- Rotação do botão
spawn(function()
    while wait() do
        if OpenButton and OpenButton.Parent then
            OpenButton.Rotation = (OpenButton.Rotation + 1) % 360
        else
            break
        end
    end
end)

--====================================
-- INTERFACE PRINCIPAL
--====================================
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 780, 0, 420)
MainFrame.Position = UDim2.new(0.5, -390, 0.5, -210)
MainFrame.BackgroundColor3 = DarkBg
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Visible = false
MainFrame.ClipsDescendants = false
MainFrame.Parent = Gui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = ThemePurple
MainStroke.Thickness = 2
MainStroke.Parent = MainFrame

MakeDraggable(MainFrame)

-- Barra de Título
local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 50)
TitleBar.Position = UDim2.new(0, 0, 0, 0)
TitleBar.BackgroundColor3 = SecondaryBg
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 12)
TitleCorner.Parent = TitleBar

local TitleIcon = Instance.new("ImageLabel")
TitleIcon.Size = UDim2.new(0, 30, 0, 30)
TitleIcon.Position = UDim2.new(0, 15, 0.5, -15)
TitleIcon.BackgroundTransparency = 1
TitleIcon.Image = "rbxassetid://97255732156702"
TitleIcon.ImageColor3 = ThemePurple
TitleIcon.Parent = TitleBar

local ScriptTitle = Instance.new("TextLabel")
ScriptTitle.Size = UDim2.new(0, 500, 0, 50)
ScriptTitle.Position = UDim2.new(0, 55, 0, 0)
ScriptTitle.BackgroundTransparency = 1
ScriptTitle.Text = "CUBNIT V5 - VERSÃO INTEGRAL DEFINITIVA"
ScriptTitle.TextColor3 = ThemePurple
ScriptTitle.Font = Enum.Font.GothamBold
ScriptTitle.TextSize = 16
ScriptTitle.TextXAlignment = Enum.TextXAlignment.Left
ScriptTitle.Parent = TitleBar

--====================================
-- SEÇÃO ESQUERDA: SLOTS
--====================================
local LeftSection = Instance.new("Frame")
LeftSection.Size = UDim2.new(0, 360, 1, -70)
LeftSection.Position = UDim2.new(0, 10, 0, 60)
LeftSection.BackgroundTransparency = 1
LeftSection.Parent = MainFrame

-- Criar Slot
local function CreateSlot(index, y)
    local Slot = {
        Target = nil,
        Viewing = false,
        Connection = nil
    }

    local SlotContainer = Instance.new("Frame")
    SlotContainer.Size = UDim2.new(1, 0, 0, 95)
    SlotContainer.Position = UDim2.new(0, 0, 0, y)
    SlotContainer.BackgroundColor3 = SecondaryBg
    SlotContainer.BorderSizePixel = 0
    SlotContainer.Parent = LeftSection

    local SlotCorner = Instance.new("UICorner")
    SlotCorner.CornerRadius = UDim.new(0, 8)
    SlotCorner.Parent = SlotContainer

    local SlotStroke = Instance.new("UIStroke")
    SlotStroke.Color = Color3.fromRGB(45, 45, 45)
    SlotStroke.Thickness = 1.5
    SlotStroke.Parent = SlotContainer

    local SlotLabel = Instance.new("TextLabel")
    SlotLabel.Size = UDim2.new(1, -10, 0, 20)
    SlotLabel.Position = UDim2.new(0, 5, 0, 3)
    SlotLabel.BackgroundTransparency = 1
    SlotLabel.Text = "Slot " .. index
    SlotLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    SlotLabel.Font = Enum.Font.GothamBold
    SlotLabel.TextSize = 11
    SlotLabel.TextXAlignment = Enum.TextXAlignment.Left
    SlotLabel.Parent = SlotContainer

    local Avatar = Instance.new("ImageButton")
    Avatar.Size = UDim2.new(0, 55, 0, 55)
    Avatar.Position = UDim2.new(0, 10, 0, 30)
    Avatar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Avatar.Image = "rbxassetid://97255732156702"
    Avatar.ImageColor3 = ThemePurple
    Avatar.Parent = SlotContainer

    local AvatarCorner = Instance.new("UICorner")
    AvatarCorner.CornerRadius = UDim.new(0, 8)
    AvatarCorner.Parent = Avatar

    local NameBox = Instance.new("TextBox")
    NameBox.Size = UDim2.new(1, -150, 0, 30)
    NameBox.Position = UDim2.new(0, 75, 0, 30)
    NameBox.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
    NameBox.Text = ""
    NameBox.PlaceholderText = "Player Name..."
    NameBox.TextColor3 = Color3.fromRGB(200, 200, 200)
    NameBox.PlaceholderColor3 = Color3.fromRGB(100, 100, 100)
    NameBox.Font = Enum.Font.Gotham
    NameBox.TextSize = 13
    NameBox.Parent = SlotContainer

    local NameCorner = Instance.new("UICorner")
    NameCorner.CornerRadius = UDim.new(0, 6)
    NameCorner.Parent = NameBox

    local ViewBtn = Instance.new("TextButton")
    ViewBtn.Size = UDim2.new(0, 75, 0, 28)
    ViewBtn.Position = UDim2.new(0, 75, 0, 65)
    ViewBtn.BackgroundColor3 = ThemePurple
    ViewBtn.Text = "View"
    ViewBtn.TextColor3 = Color3.new(1, 1, 1)
    ViewBtn.Font = Enum.Font.GothamBold
    ViewBtn.TextSize = 12
    ViewBtn.Parent = SlotContainer

    local ViewCorner = Instance.new("UICorner")
    ViewCorner.CornerRadius = UDim.new(0, 6)
    ViewCorner.Parent = ViewBtn

    local RefreshBtn = Instance.new("TextButton")
    RefreshBtn.Size = UDim2.new(0, 75, 0, 28)
    RefreshBtn.Position = UDim2.new(0, 160, 0, 65)
    RefreshBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    RefreshBtn.Text = "Refresh"
    RefreshBtn.TextColor3 = Color3.new(1, 1, 1)
    RefreshBtn.Font = Enum.Font.GothamBold
    RefreshBtn.TextSize = 12
    RefreshBtn.Parent = SlotContainer

    local RefreshCorner = Instance.new("UICorner")
    RefreshCorner.CornerRadius = UDim.new(0, 6)
    RefreshCorner.Parent = RefreshBtn

    local RefreshStroke = Instance.new("UIStroke")
    RefreshStroke.Color = ThemePurple
    RefreshStroke.Parent = RefreshBtn

    -- Lógica do Slot
    Slot.UpdateTarget = function(plr)
        if plr and plr:IsA("Player") then
            Slot.Target = plr
            NameBox.Text = plr.DisplayName
            NameBox.TextColor3 = ThemePurple
            
            local success, thumbnail = pcall(function()
                return Players:GetUserThumbnailAsync(
                    plr.UserId,
                    Enum.ThumbnailType.HeadShot,
                    Enum.ThumbnailSize.Size150x150
                )
            end)
            
            if success and thumbnail then
                Avatar.Image = thumbnail
                Avatar.ImageColor3 = Color3.new(1, 1, 1)
            end
            
            SlotStroke.Color = ThemePurple
        else
            Slot.Target = nil
            NameBox.Text = ""
            NameBox.TextColor3 = Color3.fromRGB(200, 200, 200)
            Avatar.Image = "rbxassetid://97255732156702"
            Avatar.ImageColor3 = ThemePurple
            SlotStroke.Color = Color3.fromRGB(45, 45, 45)
        end
    end

    ViewBtn.MouseButton1Click:Connect(function()
        if not Slot.Target then return end
        
        Slot.Viewing = not Slot.Viewing
        
        if Slot.Viewing then
            ViewBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            ViewBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
            SlotStroke.Color = Color3.fromRGB(255, 255, 255)
            
            Slot.Connection = RunService.RenderStepped:Connect(function()
                if Slot.Target and Slot.Target.Character then
                    local hum = Slot.Target.Character:FindFirstChildOfClass("Humanoid")
                    if hum then
                        Camera.CameraSubject = hum
                    end
                end
            end)
        else
            ViewBtn.BackgroundColor3 = ThemePurple
            ViewBtn.TextColor3 = Color3.new(1, 1, 1)
            
            if Slot.Connection then
                Slot.Connection:Disconnect()
            end
            
            SlotStroke.Color = ThemePurple
            
            if LocalPlayer.Character then
                local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                if hum then
                    Camera.CameraSubject = hum
                end
            end
        end
    end)

    RefreshBtn.MouseButton1Click:Connect(function()
        Slot.UpdateTarget(nil)
    end)

    NameBox.FocusLost:Connect(function()
        local n = NameBox.Text:lower()
        if n == "" then
            Slot.UpdateTarget(nil)
            return
        end
        
        local found = false
        for _, v in pairs(Players:GetPlayers()) do
            if v.Name:lower():sub(1, #n) == n or v.DisplayName:lower():sub(1, #n) == n then
                Slot.UpdateTarget(v)
                found = true
                break
            end
        end
        
        if not found then
            Slot.UpdateTarget(nil)
        end
    end)

    table.insert(Slots, Slot)
end

-- Criar 3 Slots
CreateSlot(1, 30)
CreateSlot(2, 135)
CreateSlot(3, 240)

--====================================
-- SEÇÃO DIREITA: COPY SKIN + UTILITIES
--====================================
local RightSection = Instance.new("Frame")
RightSection.Size = UDim2.new(0, 390, 1, -70)
RightSection.Position = UDim2.new(0, 380, 0, 60)
RightSection.BackgroundTransparency = 1
RightSection.Parent = MainFrame

-- Copy Skin Container
local CopySkinContainer = Instance.new("Frame")
CopySkinContainer.Size = UDim2.new(1, 0, 0, 120)
CopySkinContainer.Position = UDim2.new(0, 0, 0, 0)
CopySkinContainer.BackgroundColor3 = SecondaryBg
CopySkinContainer.BorderSizePixel = 0
CopySkinContainer.Parent = RightSection

local CopyCorner = Instance.new("UICorner")
CopyCorner.CornerRadius = UDim.new(0, 8)
CopyCorner.Parent = CopySkinContainer

local CopyStroke = Instance.new("UIStroke")
CopyStroke.Color = ThemePurple
CopyStroke.Thickness = 1.5
CopyStroke.Parent = CopySkinContainer

local CopySkinTitle = Instance.new("TextLabel")
CopySkinTitle.Size = UDim2.new(1, -20, 0, 25)
CopySkinTitle.Position = UDim2.new(0, 10, 0, 5)
CopySkinTitle.BackgroundTransparency = 1
CopySkinTitle.Text = "Copy Skin"
CopySkinTitle.TextColor3 = ThemePurple
CopySkinTitle.Font = Enum.Font.GothamBold
CopySkinTitle.TextSize = 15
CopySkinTitle.TextXAlignment = Enum.TextXAlignment.Left
CopySkinTitle.Parent = CopySkinContainer

-- Dropdown
local DropdownFrame = Instance.new("Frame")
DropdownFrame.Size = UDim2.new(1, -20, 0, 32)
DropdownFrame.Position = UDim2.new(0, 10, 0, 35)
DropdownFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
DropdownFrame.BorderSizePixel = 0
DropdownFrame.Parent = CopySkinContainer

local DropCorner = Instance.new("UICorner")
DropCorner.CornerRadius = UDim.new(0, 6)
DropCorner.Parent = DropdownFrame

local DropdownButton = Instance.new("TextButton")
DropdownButton.Size = UDim2.new(1, 0, 1, 0)
DropdownButton.BackgroundTransparency = 1
DropdownButton.Text = "  Select Player..."
DropdownButton.TextColor3 = Color3.fromRGB(150, 150, 150)
DropdownButton.Font = Enum.Font.Gotham
DropdownButton.TextSize = 13
DropdownButton.TextXAlignment = Enum.TextXAlignment.Left
DropdownButton.TextTruncate = Enum.TextTruncate.AtEnd
DropdownButton.Parent = DropdownFrame

local DropdownArrow = Instance.new("TextLabel")
DropdownArrow.Size = UDim2.new(0, 20, 1, 0)
DropdownArrow.Position = UDim2.new(1, -25, 0, 0)
DropdownArrow.BackgroundTransparency = 1
DropdownArrow.Text = "▼"
DropdownArrow.TextColor3 = ThemePurple
DropdownArrow.Font = Enum.Font.GothamBold
DropdownArrow.TextSize = 12
DropdownArrow.Parent = DropdownFrame

-- Lista Dropdown
local DropdownList = Instance.new("ScrollingFrame")
DropdownList.Size = UDim2.new(0, 370, 0, 150)
DropdownList.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
DropdownList.BorderSizePixel = 0
DropdownList.Visible = false
DropdownList.ScrollBarThickness = 4
DropdownList.ZIndex = 200
DropdownList.Parent = Gui

local DropListCorner = Instance.new("UICorner")
DropListCorner.CornerRadius = UDim.new(0, 6)
DropListCorner.Parent = DropdownList

local DropListStroke = Instance.new("UIStroke")
DropListStroke.Color = ThemePurple
DropListStroke.Thickness = 1.5
DropListStroke.Parent = DropdownList

local DropdownListLayout = Instance.new("UIListLayout")
DropdownListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
DropdownListLayout.Padding = UDim.new(0, 3)
DropdownListLayout.Parent = DropdownList

local function UpdateDropdownPosition()
    local dropPos = DropdownFrame.AbsolutePosition
    DropdownList.Position = UDim2.new(0, dropPos.X, 0, dropPos.Y + 35)
end

local function PopulateDropdown()
    for _, v in pairs(DropdownList:GetChildren()) do
        if v:IsA("TextButton") then
            v:Destroy()
        end
    end

    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, -10, 0, 30)
            btn.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
            btn.Text = p.DisplayName
            btn.TextColor3 = Color3.new(1, 1, 1)
            btn.Font = Enum.Font.Gotham
            btn.TextSize = 12
            btn.Parent = DropdownList

            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 5)
            btnCorner.Parent = btn

            btn.MouseButton1Click:Connect(function()
                selectedPlayerForSkin = p
                DropdownButton.Text = "  " .. p.DisplayName
                DropdownButton.TextColor3 = ThemePurple
                DropdownList.Visible = false
                DropdownArrow.Text = "▼"
            end)
        end
    end

    DropdownList.CanvasSize = UDim2.new(0, 0, 0, DropdownListLayout.AbsoluteContentSize.Y + 10)
end

DropdownButton.MouseButton1Click:Connect(function()
    DropdownList.Visible = not DropdownList.Visible
    if DropdownList.Visible then
        PopulateDropdown()
        UpdateDropdownPosition()
        DropdownArrow.Text = "▲"
    else
        DropdownArrow.Text = "▼"
    end
end)

-- Execute Copy Button
local ExecuteBtn = Instance.new("TextButton")
ExecuteBtn.Size = UDim2.new(1, -20, 0, 35)
ExecuteBtn.Position = UDim2.new(0, 10, 0, 75)
ExecuteBtn.BackgroundColor3 = ThemePurple
ExecuteBtn.Text = "EXECUTE COPY"
ExecuteBtn.TextColor3 = Color3.new(1, 1, 1)
ExecuteBtn.Font = Enum.Font.GothamBold
ExecuteBtn.TextSize = 14
ExecuteBtn.Parent = CopySkinContainer

local ExecCorner = Instance.new("UICorner")
ExecCorner.CornerRadius = UDim.new(0, 6)
ExecCorner.Parent = ExecuteBtn

-- Status Label
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, 0, 0, 20)
StatusLabel.Position = UDim2.new(0, 0, 0, 125)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = "Ready     Scanning...     Copying...     Success!"
StatusLabel.TextColor3 = Color3.fromRGB(100, 100, 100)
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextSize = 11
StatusLabel.Parent = RightSection

--====================================
-- UTILITIES CONTAINER
--====================================
local UtilitiesContainer = Instance.new("Frame")
UtilitiesContainer.Size = UDim2.new(1, 0, 0, 195)
UtilitiesContainer.Position = UDim2.new(0, 0, 0, 155)
UtilitiesContainer.BackgroundColor3 = SecondaryBg
UtilitiesContainer.BorderSizePixel = 0
UtilitiesContainer.Parent = RightSection

local UtilCorner = Instance.new("UICorner")
UtilCorner.CornerRadius = UDim.new(0, 8)
UtilCorner.Parent = UtilitiesContainer

local UtilStroke = Instance.new("UIStroke")
UtilStroke.Color = ThemePurple
UtilStroke.Thickness = 1.5
UtilStroke.Parent = UtilitiesContainer

local UtilitiesTitle = Instance.new("TextLabel")
UtilitiesTitle.Size = UDim2.new(1, -20, 0, 25)
UtilitiesTitle.Position = UDim2.new(0, 10, 0, 5)
UtilitiesTitle.Backgro
