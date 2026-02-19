"Damien RGB"
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local UserInputService = game:GetService("UserInputService")
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RGB_Gui"
screenGui.ResetOnSpawn = false
screenGui.Parent = PlayerGui
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 340, 0, 300)
frame.Position = UDim2.new(0.5, -170, 0.5, -150)
frame.BackgroundColor3 = Color3.fromRGB(45, 20, 80)
frame.BorderSizePixel = 0
frame.Active = true
frame.Parent = screenGui
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundColor3 = Color3.fromRGB(80, 0, 120)
title.Text = "DAMIEN RGB"
title.TextColor3 = Color3.fromRGB(255, 255, 0)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 22
title.Parent = frame
local nameTag = Instance.new("TextLabel")
nameTag.Size = UDim2.new(1, -20, 0, 30)
nameTag.Position = UDim2.new(0, 10, 0, 45)
nameTag.BackgroundColor3 = Color3.fromRGB(60, 0, 90)
nameTag.Text = "NameTag: " .. LocalPlayer.Name
nameTag.Font = Enum.Font.SourceSans
nameTag.TextSize = 18
nameTag.TextXAlignment = Enum.TextXAlignment.Left
nameTag.TextColor3 = Color3.fromRGB(0, 255, 255)
nameTag.Parent = frame
local bioName = Instance.new("TextLabel")
bioName.Size = UDim2.new(1, -20, 0, 30)
bioName.Position = UDim2.new(0, 10, 0, 85)
bioName.BackgroundColor3 = Color3.fromRGB(30, 60, 90)
bioName.Text = "BioName: Delta User"
bioName.Font = Enum.Font.SourceSans
bioName.TextSize = 18
bioName.TextXAlignment = Enum.TextXAlignment.Left
bioName.TextColor3 = Color3.fromRGB(255, 128, 0)
bioName.Parent = frame
spawn(function()
    while screenGui.Parent do
        for hue = 0, 1, 0.01 do
            local color = Color3.fromHSV(hue, 1, 1)
            nameTag.TextColor3 = color
            bioName.TextColor3 = color
            wait(0.05)
        end
    end
end)
local textBox = Instance.new("TextBox")
textBox.Size = UDim2.new(0.8, 0, 0, 30)
textBox.Position = UDim2.new(0.1, 0, 0, 125)
textBox.BackgroundColor3 = Color3.fromRGB(0, 120, 60)
textBox.TextColor3 = Color3.fromRGB(255, 255, 255)
textBox.Font = Enum.Font.SourceSansBold
textBox.TextSize = 18
textBox.PlaceholderText = "Type your bio here..."
textBox.Text = ""
textBox.Parent = frame
local textButton = Instance.new("TextButton")
textButton.Size = UDim2.new(0.8, 0, 0, 30)
textButton.Position = UDim2.new(0.1, 0, 0, 165)
textButton.BackgroundColor3 = Color3.fromRGB(200, 30, 80)
textButton.TextColor3 = Color3.fromRGB(255, 255, 255)
textButton.Font = Enum.Font.SourceSansBold
textButton.TextSize = 18
textButton.Text = "ENTER YOUR TEXT"
textButton.Parent = frame
textButton.MouseButton1Click:Connect(function()
    if textBox.Text ~= "" then
        bioName.Text = "BioName: " .. textBox.Text
    end
    spawn(function()
        for i = 0, 1, 0.1 do
            textButton.BackgroundColor3 = Color3.fromRGB(255, 100, 100)
            wait(0.05)
            textButton.BackgroundColor3 = Color3.fromRGB(200, 30, 80)
            wait(0.05)
        end
    end)
end)
local clearButton = Instance.new("TextButton")
clearButton.Size = UDim2.new(0.8, 0, 0, 30)
clearButton.Position = UDim2.new(0.1, 0, 0, 205)
clearButton.BackgroundColor3 = Color3.fromRGB(30, 150, 200)
clearButton.TextColor3 = Color3.fromRGB(255, 255, 255)
clearButton.Font = Enum.Font.SourceSansBold
clearButton.TextSize = 18
clearButton.Text = "CLEAR TEXT"
clearButton.Parent = frame
clearButton.MouseButton1Click:Connect(function()
    textBox.Text = ""
    spawn(function()
        for i = 0, 1, 0.1 do
            clearButton.BackgroundColor3 = Color3.fromRGB(100, 200, 255)
            wait(0.05)
            clearButton.BackgroundColor3 = Color3.fromRGB(30, 150, 200)
            wait(0.05)
        end
    end)
end)
local killButton = Instance.new("TextButton")
killButton.Size = UDim2.new(0.8, 0, 0, 30)
killButton.Position = UDim2.new(0.1, 0, 0, 245)
killButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
killButton.TextColor3 = Color3.fromRGB(255, 255, 255)
killButton.Font = Enum.Font.SourceSansBold
killButton.TextSize = 18
killButton.Text = "KILL GUI"
killButton.Parent = frame
killButton.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)
-- Draggable functionality
local dragging
local dragInput
local dragStart
local startPos
local function update(input)
    local delta = input.Position - dragStart
    frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end
title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)
title.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)
