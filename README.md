local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local event = ReplicatedStorage:WaitForChild("AdminCommand")

local gui = Instance.new("ScreenGui")
gui.Name = "AdminPanel"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(260, 220)
frame.Position = UDim2.new(0, 25, 0.5, -110)
frame.BackgroundColor3 = Color3.fromRGB(25,25,30)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0,12)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,45)
title.BackgroundTransparency = 1
title.Text = "⚡ ADMIN PANEL"
title.TextColor3 = Color3.new(1,1,1)
title.TextSize = 20
title.Font = Enum.Font.GothamBold
title.Parent = frame

local function button(text, y, callback)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(1,-30,0,40)
	b.Position = UDim2.new(0,15,0,y)
	b.BackgroundColor3 = Color3.fromRGB(55,55,65)
	b.TextColor3 = Color3.new(1,1,1)
	b.Text = text
	b.TextSize = 16
	b.Font = Enum.Font.Gotham
	b.Parent = frame

	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0,8)
	c.Parent = b

	b.MouseButton1Click:Connect(callback)
end

button("➕ เพิ่ม Level", 55, function()
	event:FireServer("Level", 1)
end)

button("⬆ เพิ่ม Level +10", 105, function()
	event:FireServer("Level", 10)
end)

button("🪽 Fly [F]", 155, function()
	toggleFly()
end)

local flying = false
local flyConnection

function toggleFly()
	flying = not flying

	if flyConnection then
		flyConnection:Disconnect()
		flyConnection = nil
	end

	local character = player.Character
	if not character then return end

	local root = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")

	if not root or not humanoid then return end

	if not flying then
		humanoid.PlatformStand = false
		return
	end

	humanoid.PlatformStand = true

	flyConnection = RunService.RenderStepped:Connect(function()
		if not flying or not root.Parent then return end

		local camera = workspace.CurrentCamera
		local direction = Vector3.zero

		if UIS:IsKeyDown(Enum.KeyCode.W) then
			direction += camera.CFrame.LookVector
		end
		if UIS:IsKeyDown(Enum.KeyCode.S) then
			direction -= camera.CFrame.LookVector
		end
		if UIS:IsKeyDown(Enum.KeyCode.A) then
			direction -= camera.CFrame.RightVector
		end
		if UIS:IsKeyDown(Enum.KeyCode.D) then
			direction += camera.CFrame.RightVector
		end
		if UIS:IsKeyDown(Enum.KeyCode.Space) then
			direction += Vector3.yAxis
		end
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
			direction -= Vector3.yAxis
		end

		if direction.Magnitude > 0 then
			direction = direction.Unit
		end

		root.AssemblyLinearVelocity = direction * 60
	end)
end

UIS.InputBegan:Connect(function(input, processed)
	if processed then return end

	if input.KeyCode == Enum.KeyCode.F then
		toggleFly()
	end
end)
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local ADMINS = {
	[123456789] = true, -- เปลี่ยนเป็น UserId ของคุณ
}

local event = Instance.new("RemoteEvent")
event.Name = "AdminCommand"
event.Parent = ReplicatedStorage

event.OnServerEvent:Connect(function(player, command, value)
	if not ADMINS[player.UserId] then
		return
	end

	if command == "Level" then
		local leaderstats = player:FindFirstChild("leaderstats")
		local level = leaderstats and leaderstats:FindFirstChild("Level")

		if level and typeof(value) == "number" then
			level.Value = math.max(1, level.Value + value)
		end
	end
end)

