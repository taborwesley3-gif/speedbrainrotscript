local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TeleportFlyGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Toggle Button
local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 150, 0, 40)
toggleButton.Position = UDim2.new(0, 20, 0, 20)
toggleButton.Text = "Open Menu"
toggleButton.Parent = screenGui

-- Menu Frame
local menuFrame = Instance.new("Frame")
menuFrame.Size = UDim2.new(0, 150, 0, 170)
menuFrame.Position = UDim2.new(0, 20, 0, 65)
menuFrame.Visible = false
menuFrame.Parent = screenGui

-- Spawn Button
local spawnButton = Instance.new("TextButton")
spawnButton.Size = UDim2.new(1, 0, 0, 50)
spawnButton.Position = UDim2.new(0, 0, 0, 0)
spawnButton.Text = "Spawn"
spawnButton.Parent = menuFrame

-- Fly Button
local flyButton = Instance.new("TextButton")
flyButton.Size = UDim2.new(1, 0, 0, 50)
flyButton.Position = UDim2.new(0, 0, 0, 55)
flyButton.Text = "Fly: OFF"
flyButton.Parent = menuFrame

-- Final Zone Button
local finalZoneButton = Instance.new("TextButton")
finalZoneButton.Size = UDim2.new(1, 0, 0, 50)
finalZoneButton.Position = UDim2.new(0, 0, 0, 110)
finalZoneButton.Text = "Final Zone"
finalZoneButton.Parent = menuFrame

-- Toggle Menu
toggleButton.MouseButton1Click:Connect(function()
	menuFrame.Visible = not menuFrame.Visible

	if menuFrame.Visible then
		toggleButton.Text = "Close Menu"
	else
		toggleButton.Text = "Open Menu"
	end
end)

-- Positions
local spawnPosition = Vector3.new(-19, 6.5, -242.7)
local finalZonePosition = Vector3.new(-20.5, 6.3, -3980.1)

-- Spawn Teleport
spawnButton.MouseButton1Click:Connect(function()
	local character = player.Character or player.CharacterAdded:Wait()
	local rootPart = character:FindFirstChild("HumanoidRootPart")

	if rootPart then
		rootPart.CFrame = CFrame.new(spawnPosition)
	end
end)

-- Final Zone Teleport
finalZoneButton.MouseButton1Click:Connect(function()
	local character = player.Character or player.CharacterAdded:Wait()
	local rootPart = character:FindFirstChild("HumanoidRootPart")

	if rootPart then
		rootPart.CFrame = CFrame.new(finalZonePosition)
	end
end)

-- Fly System
local flying = false
local speed = 150
local flyConnection

local function stopFlying()
	if flyConnection then
		flyConnection:Disconnect()
		flyConnection = nil
	end

	local character = player.Character
	if character then
		local rootPart = character:FindFirstChild("HumanoidRootPart")
		if rootPart then
			rootPart.AssemblyLinearVelocity = Vector3.zero
		end
	end

	flyButton.Text = "Fly: OFF"
end

local function startFlying()
	local character = player.Character or player.CharacterAdded:Wait()
	local rootPart = character:WaitForChild("HumanoidRootPart")

	flyButton.Text = "Fly: ON"

	flyConnection = RunService.RenderStepped:Connect(function()
		local moveDirection = Vector3.zero
		local camera = workspace.CurrentCamera

		if UserInputService:IsKeyDown(Enum.KeyCode.W) then
			moveDirection += camera.CFrame.LookVector
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.S) then
			moveDirection -= camera.CFrame.LookVector
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.A) then
			moveDirection -= camera.CFrame.RightVector
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.D) then
			moveDirection += camera.CFrame.RightVector
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			moveDirection += Vector3.yAxis
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
			moveDirection -= Vector3.yAxis
		end

		if moveDirection.Magnitude > 0 then
			rootPart.AssemblyLinearVelocity = moveDirection.Unit * speed
		else
			rootPart.AssemblyLinearVelocity = Vector3.zero
		end
	end)
end

flyButton.MouseButton1Click:Connect(function()
	flying = not flying

	if flying then
		startFlying()
	else
		stopFlying()
	end
end)
