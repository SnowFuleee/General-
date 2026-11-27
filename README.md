local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local function pularAnimacaoGiro()
	-- Exemplo: procurar uma tela de giro dentro de PlayerGui e ocultar/desativar
	for _, gui in ipairs(playerGui:GetDescendants()) do
		if gui:IsA("GuiObject") then
			local nome = string.lower(gui.Name)
			if string.find(nome, "general") or string.find(nome, "spin") or string.find(nome, "roll") then
				-- Ajuste aqui conforme o comportamento da UI do jogo
				if gui:IsA("ScreenGui") then
					gui.Enabled = false
				elseif gui:IsA("Frame") then
					gui.Visible = false
				end
			end
		end
	end
end

-- Executa ao iniciar e monitora novas telas criadas
pularAnimacaoGiro()
playerGui.DescendantAdded:Connect(function(descendant)
	if descendant:IsA("GuiObject") then
		task.wait(0.05)
		pularAnimacaoGiro()
	end
end)
