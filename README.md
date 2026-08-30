# 8wiw8w8w
7ww7
-- SWILL | MOBILE SAN DIEGO FARM v2.0
-- Загружай через loadstring
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")
local humanoid = char:WaitForChild("Humanoid")

local config = {
    boxPoints = {
        Vector3.new(-245.5, 4.2, 312.8),
        Vector3.new(-180.3, 5.0, 580.1),
        Vector3.new(-310.7, 4.8, 490.3),
    },
    sellPoint = Vector3.new(-400.0, 4.5, 200.0),
    washPoint = Vector3.new(-220.0, 4.5, 400.0),
    carModel = "PoliceCharger",
    moneyPerWash = 15000,
    speed = 80,
}

local function moveTo(pos)
    local tween = game:GetService("TweenService"):Create(hrp, TweenInfo.new(
        (hrp.Position - pos).Magnitude / config.speed,
        Enum.EasingStyle.Linear
    ), {CFrame = CFrame.new(pos)})
    tween:Play()
    tween.Completed:Wait()
end

local function findCar()
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("VehicleSeat") and obj.Parent and string.find(obj.Parent.Name, config.carModel) then
            local car = obj.Parent
            if (car.PrimaryPart.Position - hrp.Position).Magnitude < 60 then
                return car
            end
        end
    end
    return nil
end

local function enterCar(car)
    local seat = car:FindFirstChild("VehicleSeat")
    if seat then
        humanoid.Sit = true
        hrp.CFrame = seat.CFrame
        task.wait(0.5)
        return true
    end
    return false
end

local function collectBoxes()
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Part") and obj.Name:find("Box") and obj:FindFirstChild("ClickDetector") then
            moveTo(obj.Position + Vector3.new(0, 2, 0))
            fireclickdetector(obj:FindFirstChild("ClickDetector"))
            task.wait(0.3)
        end
    end
end

local function sellItems()
    local remote = game.ReplicatedStorage:FindFirstChild("SellAll")
    if remote then remote:FireServer() end
    task.wait(1)
end

local function washMoney()
    local remote = game.ReplicatedStorage:FindFirstChild("WashMoney")
    if remote then remote:FireServer(config.moneyPerWash) end
    task.wait(2)
end

local function autoFarm()
    while true do
        local car = findCar()
        if car and not enterCar(car) then
            local template = game.ReplicatedStorage:FindFirstChild("Vehicles"):FindFirstChild(config.carModel)
            if template then
                local newCar = template:Clone()
                newCar:SetPrimaryPartCFrame(CFrame.new(config.boxPoints[1] + Vector3.new(10, 0, 0)))
                newCar.Parent = workspace
                task.wait(1)
                car = newCar
                enterCar(car)
            end
        end
        collectBoxes()
        moveTo(config.sellPoint)
        sellItems()
        moveTo(config.washPoint)
        washMoney()
        moveTo(config.boxPoints[1])
        task.wait(2)
    end
end

-- GUI (мобильное)
local gui = Instance.new("ScreenGui")
gui.Parent = player.PlayerGui
gui.Name = "SWILL_Mobile"

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0.9, 0, 0, 250)
mainFrame.Position = UDim2.new(0.05, 0, 0.5, -125)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
mainFrame.BackgroundTransparency = 0.2
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 50)
title.Text = "SWILL | SAN DIEGO"
title.TextColor3 = Color3.fromRGB(255, 200, 0)
title.BackgroundTransparency = 1
title.TextScaled = true
title.Parent = mainFrame

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, 0, 0, 30)
status.Position = UDim2.new(0, 0, 0, 50)
status.Text = "Статус: готов"
status.TextColor3 = Color3.fromRGB(100, 255, 100)
status.BackgroundTransparency = 1
status.TextScaled = true
status.Parent = mainFrame

local function makeBigBtn(text, y, color, cb)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 45)
    btn.Position = UDim2.new(0.05, 0, 0, y)
    btn.Text = text
    btn.TextScaled = true
    btn.BackgroundColor3 = color or Color3.fromRGB(60, 60, 80)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Parent = mainFrame
    btn.MouseButton1Click:Connect(cb)
    return btn
end

local isFarming = false
local farmThread = nil

makeBigBtn("▶ СТАРТ ФАРМ", 85, Color3.fromRGB(50, 200, 50), function()
    if isFarming then
        isFarming = false
        status.Text = "Фарм остановлен"
        if farmThread then task.cancel(farmThread) end
    else
        isFarming = true
        status.Text = "Фарм запущен..."
        farmThread = task.spawn(autoFarm)
    end
end)

makeBigBtn("📦 Собрать ящики", 140, Color3.fromRGB(60, 60, 80), function()
    status.Text = "Сбор..."
    collectBoxes()
    status.Text = "Готово"
end)

makeBigBtn("💰 Продать + отмыть", 195, Color3.fromRGB(80, 60, 120), function()
    status.Text = "Продажа..."
    sellItems()
    washMoney()
    status.Text = "Готово"
end)

print("[SWILL MOBILE] Скрипт загружен. Кнопки адаптированы под сенсор.")
