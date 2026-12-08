-- BHC SCRIPTER - VERSÃO TEU JOGO (Roblox Studio)
-- Feito pra treino da crew BHC

local player = game.Players.LocalPlayer
local gui = script.Parent
local frame = gui:WaitForChild("Frame")
local titulo = frame:WaitForChild("Titulo") -- TextLabel escrito BHC SCRIPTER
local senhaBox = frame:WaitForChild("SenhaBox") -- TextBox pra digitar a senha
local entrarBtn = frame:WaitForChild("EntrarBtn") -- Botão ENTRAR
local menuFrame = frame:WaitForChild("MenuFrame") -- Frame que aparece depois da senha

local flyBox = menuFrame:WaitForChild("FlyBox") -- TextBox velocidade do FLY
local flyBtn = menuFrame:WaitForChild("FlyBtn")
local speedBox = menuFrame:WaitForChild("SpeedBox") -- TextBox velocidade do SPEED
local speedBtn = menuFrame:WaitForChild("SpeedBtn")
local espBtn = menuFrame:WaitForChild("EspBtn")
local hitboxBtn = menuFrame:WaitForChild("HitboxBtn")

titulo.Text = "BHC SCRIPTER"
menuFrame.Visible = false
local espLigado = false
local flyLigado = false

-- 1. SENHA
entrarBtn.MouseButton1Click:Connect(function()
	if senhaBox.Text == "bhctop1" then
		titulo.Text = "BEM-VINDO, BHC! 🔥"
		task.wait(0.5)
		menuFrame.Visible = true
		senhaBox.Visible = false
		entrarBtn.Visible = false
	else
		titulo.Text = "SENHA ERRADA! ❌"
		senhaBox.Text = ""
	end
end)

-- 2. SPEED
speedBtn.MouseButton1Click:Connect(function()
	local velocidade = tonumber(speedBox.Text) or 16
	local char = player.Character
	if char and char:FindFirstChild("Humanoid") then
		char.Humanoid.WalkSpeed = velocidade
	end
end)

-- 3. FLY SIMPLES (só no teu jogo)
flyBtn.MouseButton1Click:Connect(function()
	flyLigado = not flyLigado
	local char = player.Character
	if not char then return end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end
	
	if flyLigado then
		flyBtn.Text = "FLY: ON"
		local velocidadeFly = tonumber(flyBox.Text) or 50
		-- Aqui no teu jogo tu pode usar BodyVelocity / mover com CFrame
		-- Exemplo simples: deixa o player flutuando
		root.AssemblyLinearVelocity = Vector3.new(0, velocidadeFly, 0)
	else
		flyBtn.Text = "FLY: OFF"
		root.AssemblyLinearVelocity = Vector3.new(0,0,0)
	end
end)

-- 4. ESP (Highlight oficial, só no teu jogo)
espBtn.MouseButton1Click:Connect(function()
	espLigado = not espLigado
	espBtn.Text = espLigado and "ESP: ON" or "ESP: OFF"
	for _, outro in pairs(game.Players:GetPlayers()) do
		if outro ~= player and outro.Character then
			if espLigado then
				if not outro.Character:FindFirstChild("BHC_Highlight") then
					local h = Instance.new("Highlight")
					h.Name = "BHC_Highlight"
					h.FillColor = Color3.fromRGB(255, 0, 0)
					h.Parent = outro.Character
				end
			else
				local h = outro.Character:FindFirstChild("BHC_Highlight")
				if h then h:Destroy() end
			end
		end
	end
end)

-- 5. HITBOX DO BONECO DE TREINO
hitboxBtn.MouseButton1Click:Connect(function()
	local dummy = workspace:FindFirstChild("DummyTreino")
	if dummy and dummy:FindFirstChild("HumanoidRootPart") then
		dummy.HumanoidRootPart.Size = Vector3.new(10, 10, 10)
		dummy.HumanoidRootPart.Transparency = 0.5
		hitboxBtn.Text = "HITBOX: GIGANTE"
	end
end)
