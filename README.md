--[[
    Blox Fruits Complex UI Script
    Author: NTZBR
    Description: Uma UI avançada com várias opções para o Blox Fruits.
    AVISO: Use scripts de terceiros por sua conta e risco. Siga sempre os Termos de Serviço da Roblox.
    Este script é para fins educacionais.
]]

-- Carregar UI Library (exemplo: Rayfield)
-- Você pode substituir esta parte por outra library que prefira!
local Rayfield = loadstring(game:HttpGet("https://raw.githubusercontent.com/shlexware/Rayfield/main/source.lua"))()

local Window = Rayfield:CreateWindow({
    Name = "Blox Fruits Complex Hub",
    LoadingTitle = "Blox Fruits Hub",
    LoadingSubtitle = "by NTZBR",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "BloxFruitsHub", -- Nome da pasta
    },
    Discord = {
        Enabled = false,
        Invite = "", -- Invite do Discord
        RememberJoins = false
    },
    KeySystem = false,
    KeySettings = {
        Title = "Blox Fruits Key",
        Subtitle = "Key System",
        Note = "Entre no Discord para obter a key",
        FileName = "BloxFruitsKey",
        SaveKey = true,
        GrabKeyFromSite = false,
        Key = ""
    }
})

-- Tabs
local MainTab = Window:CreateTab("Main", 4483362458)
local FarmTab = Window:CreateTab("Auto Farm", 4483362458)
local MiscTab = Window:CreateTab("Misc", 4483362458)
local TeleportTab = Window:CreateTab("Teleport", 4483362458)
local StatsTab = Window:CreateTab("Stats", 4483362458)
local FruitsTab = Window:CreateTab("Fruits", 4483362458)

-- Main Tab
MainTab:CreateSection("Player")
MainTab:CreateSlider({
    Name = "WalkSpeed",
    Range = {16, 100},
    Increment = 1,
    Suffix = "Speed",
    CurrentValue = 16,
    Callback = function(Value)
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = Value
    end,
})

MainTab:CreateSlider({
    Name = "JumpPower",
    Range = {50, 250},
    Increment = 1,
    Suffix = "Power",
    CurrentValue = 50,
    Callback = function(Value)
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = Value
    end,
})

MainTab:CreateButton({
    Name = "Fly (Infinite Jump)",
    Callback = function()
        local player = game.Players.LocalPlayer
        local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.UseJumpPower = true
            local jumping = true
            game:GetService("UserInputService").JumpRequest:Connect(function()
                if jumping then
                    humanoid:ChangeState("Jumping")
                end
            end)
        end
        Rayfield:Notify("Fly ativado!", "Pressione espaço para voar infinitamente.", 4483362458)
    end,
})

-- Auto Farm Tab
FarmTab:CreateSection("Auto Farm")
FarmTab:CreateToggle({
    Name = "Auto Farm Level",
    CurrentValue = false,
    Callback = function(Value)
        _G.AutoFarmLevel = Value
        while _G.AutoFarmLevel do
            -- Coloque aqui sua lógica de auto farm
            wait(1)
        end
    end,
})

FarmTab:CreateToggle({
    Name = "Auto Farm Boss",
    CurrentValue = false,
    Callback = function(Value)
        _G.AutoFarmBoss = Value
        while _G.AutoFarmBoss do
            -- Lógica para farmar boss
            wait(1)
        end
    end,
})

FarmTab:CreateDropdown({
    Name = "Selecionar Boss",
    Options = {"Gorilla King", "Bobby", "Yeti", "Vice Admiral"},
    CurrentOption = "Gorilla King",
    Callback = function(Option)
        _G.SelectedBoss = Option
    end,
})

FarmTab:CreateToggle({
    Name = "Auto Collect Drops",
    CurrentValue = false,
    Callback = function(Value)
        _G.AutoCollectDrops = Value
        while _G.AutoCollectDrops do
            -- Lógica para coletar drops automaticamente
            wait(1)
        end
    end,
})

-- Misc Tab
MiscTab:CreateSection("Diversos")
MiscTab:CreateButton({
    Name = "Redeem All Codes",
    Callback = function()
        local codes = {"SUB2GAMERROBOT", "SUB2NOOBMASTER123", "TANTAIGAMING", "STRAWHATMAINE"}
        for _, code in pairs(codes) do
            game:GetService("ReplicatedStorage").Remotes.RedeemCode:InvokeServer(code)
        end
        Rayfield:Notify("Códigos resgatados!", "Todos os códigos foram usados.", 4483362458)
    end,
})

MiscTab:CreateToggle({
    Name = "No Clip",
    CurrentValue = false,
    Callback = function(Value)
        _G.NoClip = Value
        local player = game.Players.LocalPlayer
        while _G.NoClip do
            for _, part in pairs(player.Character:GetChildren()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
            wait()
        end
    end,
})

-- Teleport Tab
TeleportTab:CreateSection("Teleporte Rápido")
TeleportTab:CreateDropdown({
    Name = "Selecionar Ilha",
    Options = {"Starter Island", "Jungle", "Pirate Village", "Desert", "Frozen Village", "Marine Fortress"},
    CurrentOption = "Starter Island",
    Callback = function(Option)
        _G.SelectedIsland = Option
    end,
})

TeleportTab:CreateButton({
    Name = "Teleportar",
    Callback = function()
        local locations = {
            ["Starter Island"] = Vector3.new(1059, 16, 1547),
            ["Jungle"] = Vector3.new(-1335, 21, 331),
            ["Pirate Village"] = Vector3.new(-1147, 4, 3828),
            ["Desert"] = Vector3.new(1094, 16, 4193),
            ["Frozen Village"] = Vector3.new(117, 22, -1386),
            ["Marine Fortress"] = Vector3.new(-4500, 20, 4286)
        }
        local position = locations[_G.SelectedIsland]
        if position then
            game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(position)
            Rayfield:Notify("Teleportado!", "Você foi teleportado para ".._G.SelectedIsland, 4483362458)
        end
    end,
})

-- Stats Tab
StatsTab:CreateSection("Distribuir Pontos")
StatsTab:CreateSlider({
    Name = "Pontos em Melee",
    Range = {0, 1000},
    Increment = 1,
    Suffix = "pts",
    CurrentValue = 0,
    Callback = function(Value)
        -- Lógica para distribuir pontos
    end,
})
StatsTab:CreateSlider({
    Name = "Pontos em Defesa",
    Range = {0, 1000},
    Increment = 1,
    Suffix = "pts",
    CurrentValue = 0,
    Callback = function(Value)
        -- Lógica para distribuir pontos
    end,
})

-- Fruits Tab
FruitsTab:CreateSection("Frutas")
FruitsTab:CreateDropdown({
    Name = "Selecionar Fruta",
    Options = {"Light", "Flame", "Ice", "Dark", "Bomb"},
    CurrentOption = "Light",
    Callback = function(Option)
        _G.SelectedFruit = Option
    end,
})

FruitsTab:CreateButton({
    Name = "Comprar Fruta",
    Callback = function()
        -- Exemplo de compra de fruta
        Rayfield:Notify("Compra de Fruta", "Fruta ".._G.SelectedFruit.." comprada (simulado)", 4483362458)
    end,
})

FruitsTab:CreateButton({
    Name = "Store Fruit",
    Callback = function()
        -- Lógica para armazenar fruta
        Rayfield:Notify("Fruta armazenada!", "Sua fruta foi enviada para o inventário.", 4483362458)
    end,
})

-- Notificações de boas-vindas
Rayfield:Notify("Bem-vindo ao Hub!", "Aproveite o script avançado de Blox Fruits.", 4483362458)
