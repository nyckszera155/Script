--// ========= CARREGAR RAYFIELD ========= \\--
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

--// ========= VARIÁVEIS DO AIMBOT ========= \\--
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local Camera = workspace.CurrentCamera

local AimbotEnabled = false
local TeamCheck = true
local Smoothness = 0.15
local TargetPart = "Head"
local FOV = 200

--// ========= CRIA CÍRCULO DE FOV ========= \\--
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 40
FOVCircle.Radius = FOV
FOVCircle.Filled = false
FOVCircle.Visible = true

--// -------- Atualizar posição do FOV --------
RunService.RenderStepped:Connect(function()
	FOVCircle.Position = UserInputService:GetMouseLocation()
end)

--// ========= FUNÇÕES DO AIMBOT ========= \\--
local function IsEnemy(player)
	if not TeamCheck then return true end
	if player.Team == nil or LocalPlayer.Team == nil then return true end
	return player.Team ~= LocalPlayer.Team
end

local function GetClosestEnemy()
	local closest = nil
	local minDist = math.huge

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and IsEnemy(plr) then
			local char = plr.Character
			local part = char and char:FindFirstChild(TargetPart)

			if part then
				local screenPos, onScreen = Camera:WorldToScreenPoint(part.Position)
				if onScreen then
					local mousePos = UserInputService:GetMouseLocation()
					local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude

					if dist < minDist and dist <= FOV then
						minDist = dist
						closest = part
					end
				end
			end
		end
	end
	return closest
end

RunService.RenderStepped:Connect(function()
	if AimbotEnabled then
		local target = GetClosestEnemy()
		if target then
			local direction = (target.Position - Camera.CFrame.Position).Unit
			local newCFrame = CFrame.new(Camera.CFrame.Position, Camera.CFrame.Position + direction)

			Camera.CFrame = Camera.CFrame:Lerp(newCFrame, Smoothness)
		end
	end
end)

--// ========= GUI ESTILO RAYFIELD ========= \\--

local Window = Rayfield:CreateWindow({
	Name = "Free Aimbot",
	LoadingTitle = "Carregando...",
	LoadingSubtitle = "by Nyck",
	ConfigurationSaving = {
		Enabled = true,
		FileName = "FreeAimbotSettings"
	},
})

local AimbotTab = Window:CreateTab("Aimbot", 4483362458)
local SettingsTab = Window:CreateTab("Configurações", 4483362458)

-- ========== TOGGLES ==========

AimbotTab:CreateToggle({
	Name = "Ativar Aimbot",
	CurrentValue = false,
	Callback = function(v)
		AimbotEnabled = v
	end
})

SettingsTab:CreateToggle({
	Name = "Evitar aliados",
	CurrentValue = true,
	Callback = function(v)
		TeamCheck = v
	end
})

-- ========== SLIDERS ==========

SettingsTab:CreateSlider({
	Name = "FOV",
	Range = {50, 500},
	Increment = 5,
	CurrentValue = 200,
	Callback = function(v)
		FOV = v
		FOVCircle.Radius = v
	end
})

SettingsTab:CreateSlider({
	Name = "Suavidade da mira",
	Range = {0.05, 1},
	Increment = 0.01,
	CurrentValue = Smoothness,
	Callback = function(v)
		Smoothness = v
	end
})

-- ========== DROPDOWN ==========

SettingsTab:CreateDropdown({
	Name = "Parte para mirar",
	Options = {"Head", "UpperTorso", "HumanoidRootPart"},
	CurrentOption = {"Head"},
	Callback = function(opt)
		TargetPart = opt[1]
	end
})

--// ========= BOTÃO MOBILE “MIRAR” ========= \\--
if UserInputService.TouchEnabled then
	local Button = Instance.new("TextButton")
	Button.Text = "Mirar"
	Button.Size = UDim2.new(0, 140, 0, 60)
	Button.Position = UDim2.new(0.8, 0, 0.7, 0)
	Button.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
	Button.TextColor3 = Color3.new(1,1,1)
	Button.TextScaled = true
	Button.BorderSizePixel = 0
	Button.Parent = LocalPlayer:WaitForChild("PlayerGui")

	Button.MouseButton1Down:Connect(function()
		AimbotEnabled = true
	end)

	Button.MouseButton1Up:Connect(function()
		AimbotEnabled = false
	end)
end
