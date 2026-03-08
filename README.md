-- Made by AspectorX, V2 of OS Aim Assist Script.

-- SERVICES
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

-- PLAYER / CAMERA
local player = Players.LocalPlayer
local camera = Workspace.CurrentCamera

-- RETICLE
local reticle = player.PlayerGui:WaitForChild("ReticleGui"):WaitForChild("Reticle")

-- ================= SETTINGS =================
local AIM_ENABLED = false

local MAX_DISTANCE = 450
local LOCK_RADIUS = 110
local SWITCH_DELAY = 0.15

-- Head lock tuning
local BASE_STRENGTH = 0.06
local MAX_STRENGTH = 0.34

local BASE_PREDICTION = 0.04
local MAX_PREDICTION = 0.14

local HEAD_OFFSET = Vector3.new(0, 0.18, 0) -- raises aim slightly for headshots

-- ================= STATE =================
local currentTarget = nil
local lastSwitch = 0
local lockedPoint = nil -- stabilizer

-- ================= TOGGLE BUTTON =================
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.ResetOnSpawn = false

local button = Instance.new("TextButton", gui)
button.Size = UDim2.fromOffset(120, 40)
button.Position = UDim2.fromScale(0.05, 0.6)
button.Text = "AIM : OFF"
button.TextScaled = true
button.BackgroundColor3 = Color3.fromRGB(40,40,40)
button.TextColor3 = Color3.new(1,1,1)
button.Active = true
button.Draggable = true

Instance.new("UICorner", button).CornerRadius = UDim.new(0,12)

button.MouseButton1Click:Connect(function()
	AIM_ENABLED = not AIM_ENABLED
	button.Text = AIM_ENABLED and "AIM : ON" or "AIM : OFF"
	currentTarget = nil
	lockedPoint = nil
end)

-- ================= LINE OF SIGHT =================
local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Blacklist
rayParams.IgnoreWater = true

local function hasLOS(part)
	rayParams.FilterDescendantsInstances = { player.Character }
	local origin = camera.CFrame.Position
	local dir = part.Position - origin
	local res = Workspace:Raycast(origin, dir, rayParams)
	return not res or res.Instance:IsDescendantOf(part.Parent)
end

-- ================= TARGET COLLECTION =================
local function getCandidates()
	local list = {}
	local center = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character then
			local hum = plr.Character:FindFirstChild("Humanoid")
			local head = plr.Character:FindFirstChild("Head")

			if hum and head and hum.Health > 0 then
				local dist3d = (head.Position - camera.CFrame.Position).Magnitude
				if dist3d <= MAX_DISTANCE then
					local screenPos, onScreen = camera:WorldToViewportPoint(head.Position)
					if onScreen then
						local dist2d = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
						if dist2d <= LOCK_RADIUS and hasLOS(head) then
							table.insert(list, {
								part = head,
								dist = dist2d,
								worldDist = dist3d
							})
						end
					end
				end
			end
		end
	end

	table.sort(list, function(a,b)
		return a.dist < b.dist
	end)

	return list
end

-- ================= AIM LOOP =================
RunService.RenderStepped:Connect(function()
	if not AIM_ENABLED then
		reticle.BackgroundColor3 = Color3.new(1,1,1)
		return
	end

	local candidates = getCandidates()

	if #candidates > 0 then
		if not currentTarget or tick() - lastSwitch > SWITCH_DELAY then
			currentTarget = candidates[1]
			lastSwitch = tick()
			lockedPoint = nil
		end
	else
		currentTarget = nil
		lockedPoint = nil
	end

	if currentTarget then
		local head = currentTarget.part
		local dist = currentTarget.worldDist

		-- distance scaling
		local distAlpha = math.clamp(dist / MAX_DISTANCE, 0, 1)
		local strength = MAX_STRENGTH - (distAlpha * (MAX_STRENGTH - BASE_STRENGTH))
		local prediction = BASE_PREDICTION + (1 - distAlpha) * (MAX_PREDICTION - BASE_PREDICTION)

		-- predicted head position
		local predicted = head.Position
			+ head.AssemblyLinearVelocity * prediction
			+ HEAD_OFFSET

		-- stabilize lock point
		if not lockedPoint then
			lockedPoint = predicted
		else
			lockedPoint = lockedPoint:Lerp(predicted, 0.25)
		end

		local desired = CFrame.lookAt(camera.CFrame.Position, lockedPoint)
		camera.CFrame = camera.CFrame:Lerp(desired, strength)

		reticle.BackgroundColor3 = Color3.fromRGB(255,60,60)
	else
		reticle.BackgroundColor3 = Color3.new(1,1,1)
	end
end)
