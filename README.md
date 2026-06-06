if game.PlaceId ~= 6961824067 then return end

if getgenv().UltimateKickLoopLoaded then
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "[ ⚠️ 시스템 ]",
        Text = "이미 스크립트가 실행 중입니다!",
        Duration = 3
    })
    return
end
getgenv().UltimateKickLoopLoaded = true

-- [ 서비스 및 기본 변수 설정 ]
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")
local RunService = game:GetService("RunService")
local rs = ReplicatedStorage

local plr = Players.LocalPlayer
local inv = workspace:FindFirstChild(plr.Name .. "SpawnedInToys") or workspace:WaitForChild(plr.Name .. "SpawnedInToys")

local CharacterEvents = ReplicatedStorage:WaitForChild("CharacterEvents")
local StruggleEvent   = CharacterEvents:WaitForChild("Struggle")
local RagdollRemote   = CharacterEvents:WaitForChild("RagdollRemote")

local function Notify(title, text, duration)
    StarterGui:SetCore("SendNotification", {
        Title = title,
        Text = text,
        Duration = duration or 3,
    })
end

-- [ GrabEvents 설정 ]
local G = ReplicatedStorage:WaitForChild("GrabEvents")
if G:FindFirstChild("EndGrabEarly") then
    G:FindFirstChild("EndGrabEarly"):Destroy()
end
Instance.new("RemoteEvent", G).Name = "EndGrabEarly"

local GrabEvents = ReplicatedStorage:WaitForChild("GrabEvents")
local CreateGrabLine = GrabEvents:WaitForChild("CreateGrabLine")
local SetNetworkOwner = GrabEvents:WaitForChild("SetNetworkOwner")
local DestroyGrabLine = GrabEvents:WaitForChild("DestroyGrabLine")

-- [ GUI 설정 ]
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/deividcomsono/Obsidian/main/Library.lua"))()
local Window = Library:CreateWindow({Title = "Kick Loop Ultimate", Center = true, AutoShow = true})

local MainTab = Window:AddTab("메인 설정", "swords")
local LeftBox = MainTab:AddLeftGroupbox("컨트롤 패널")
local RightBox = MainTab:AddRightGroupbox("오프셋 설정")

local selectedTargetName = nil
local offsetX = 0
local offsetY = 15
local offsetZ = 0

-- [ AntiGrab 제어 변수 및 함수 ]
local AntiGrabEnabled = false
local AntiGrabConn = nil
local lastRemoteFire = 0
local ZERO_VECTOR = Vector3.zero

local function stopAntiGrab()
    if AntiGrabConn then AntiGrabConn:Disconnect(); AntiGrabConn = nil end
    local char = plr.Character
    if char then
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if hrp then hrp.Anchored = false end
    end
end

local function startAntiGrab()
    stopAntiGrab()
    AntiGrabConn = RunService.Heartbeat:Connect(function()
        if not AntiGrabEnabled then return end
        local char = plr.Character
        if not char then return end
        
        local hum = char:FindFirstChildOfClass("Humanoid")
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not (hum and hrp) then return end

        local isHeld = plr:FindFirstChild("IsHeld") and plr.IsHeld.Value
        
        if isHeld or hum.Sit or hum.PlatformStand or hum:GetState() == Enum.HumanoidStateType.Physics then
            if hum.MoveDirection.Magnitude <= 0.05 then
                hrp.Anchored = true
                hrp.AssemblyLinearVelocity = ZERO_VECTOR
            else
                hrp.Anchored = false
            end
            
            if hum:FindFirstChild("Ragdolled") then hum.Ragdolled.Value = false end
            hum.Sit = false
            hum.PlatformStand = false
            hum:ChangeState(Enum.HumanoidStateType.GettingUp)

            local currentTime = tick()
            if currentTime - lastRemoteFire > 0.2 then
                RagdollRemote:FireServer(hrp, 0)
                StruggleEvent:FireServer()
                lastRemoteFire = currentTime
            end

            for _, v in pairs(char:GetDescendants()) do
                if (v:IsA("Weld") or v:IsA("WeldConstraint")) and (v.Name:match("Grab") or v.Name:match("Hold")) then
                    v:Destroy()
                end
            end
        else
            hrp.Anchored = false
        end
    end)
end

LeftBox:AddToggle("AntiGrabToggle", {
    Text = "AntiGrab (안티 그랩)",
    Default = false,
    Callback = function(Value)
        AntiGrabEnabled = Value
        if Value then startAntiGrab() else stopAntiGrab() end
    end
})

-- [ Kick Loop I (Y값 20 고정 버전) ]
LeftBox:AddToggle("KickLoop1Toggle", {
    Text = "Kick Loop I",
    Default = false,
    Callback = function(v)
        getgenv().KickLoop1Active = v
        if v then
            task.spawn(function()
                while getgenv().KickLoop1Active do
                    if not selectedTargetName then 
                        task.wait(0.1) 
                        continue 
                    end
                    
                    local targetPlayer = Players:FindFirstChild(selectedTargetName)
                    local myChar = plr.Character
                    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
                    local tgtChar = targetPlayer and targetPlayer.Character
                    local tgtRoot = tgtChar and tgtChar:FindFirstChild("HumanoidRootPart")
                    local tgtHead = tgtChar and tgtChar:FindFirstChild("Head")
                    local tgtHum = tgtChar and tgtChar:FindFirstChild("Humanoid")

                    if myRoot and tgtRoot and tgtHead and tgtHum and tgtHum.Health > 0 then
                        local distance = (myRoot.Position - tgtRoot.Position).Magnitude
                        
                        if distance <= 25 then
                            while getgenv().KickLoop1Active and tgtHead and tgtHead.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then
                                            isMine = true
                                        end
                                    end)
                                end
                                if isMine then break end
                                
                                pcall(function()
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.0094)
                            end

                            while getgenv().KickLoop1Active and tgtRoot and tgtRoot.Parent and myRoot and myRoot.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then isMine = true end
                                    end)
                                end
                                if not isMine then break end

                                pcall(function()
                                    -- [수정] 내 위치 기준으로 Y값만 정확히 20 상공에 고정시킵니다.
                                    tgtRoot.CFrame = myRoot.CFrame * CFrame.new(offsetX, 20, offsetZ)
                                    tgtRoot.AssemblyLinearVelocity = Vector3.zero
                                    tgtRoot.AssemblyAngularVelocity = Vector3.zero
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.0094)
                                pcall(function()
                                    DestroyGrabLine:FireServer(tgtRoot)
                                end)
                                task.wait(0.0094)
                            end
                        else
                            local originalCFrame = myRoot.CFrame
                            pcall(function()
                                myRoot.CFrame = tgtRoot.CFrame * CFrame.new(-2, 0, 0)
                                myRoot.AssemblyLinearVelocity = Vector3.zero
                            end)

                            while getgenv().KickLoop1Active and tgtHead and tgtHead.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then
                                            isMine = true
                                        end
                                    end)
                                end
                                if isMine then break end
                                
                                pcall(function()
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.0094)
                            end

                            if myRoot and getgenv().KickLoop1Active then
                                pcall(function()
                                    myRoot.CFrame = originalCFrame
                                end)
                            end

                            while getgenv().KickLoop1Active and tgtRoot and tgtRoot.Parent and myRoot and myRoot.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then isMine = true end
                                    end)
                                end
                                if not isMine then break end

                                pcall(function()
                                    -- [수정] 원거리 끌어오기 상태에서도 Y값을 20으로 고정합니다.
                                    tgtRoot.CFrame = myRoot.CFrame * CFrame.new(offsetX, 20, offsetZ)
                                    tgtRoot.AssemblyLinearVelocity = Vector3.zero
                                    tgtRoot.AssemblyAngularVelocity = Vector3.zero
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.0094)
                                pcall(function()
                                    DestroyGrabLine:FireServer(tgtRoot)
                                end)
                                task.wait(0.0094)
                            end
                        end
                    end
                    task.wait(0.0094)
                end
            end)
        end
    end
})

-- [ Kick Loop II ]
LeftBox:AddToggle("KickLoop2Toggle", {
    Text = "Kick Loop II",
    Default = false,
    Callback = function(v)
        getgenv().KickLoop2Active = v
        if v then
            task.spawn(function()
                while getgenv().KickLoop2Active do
                    if not selectedTargetName then 
                        task.wait(0.1) 
                        continue 
                    end
                    
                    local targetPlayer = Players:FindFirstChild(selectedTargetName)
                    local myChar = plr.Character
                    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
                    local tgtChar = targetPlayer and targetPlayer.Character
                    local tgtRoot = tgtChar and tgtChar:FindFirstChild("HumanoidRootPart")
                    local tgtHead = tgtChar and tgtChar:FindFirstChild("Head")
                    local tgtHum = tgtChar and tgtChar:FindFirstChild("Humanoid")

                    if myRoot and tgtRoot and tgtHead Center and tgtHum and tgtHum.Health > 0 then
                        local distance = (myRoot.Position - tgtRoot.Position).Magnitude
                        
                        if distance <= 25 then
                            while getgenv().KickLoop2Active and tgtHead and tgtHead.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then
                                            isMine = true
                                        end
                                    end)
                                end
                                if isMine then break end
                                
                                pcall(function()
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.01)
                            end

                            while getgenv().KickLoop2Active and tgtRoot and tgtRoot.Parent and myRoot and myRoot.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then isMine = true end
                                    end)
                                end
                                if not isMine then break end

                                pcall(function()
                                    local grabCFrame = CFrame.new(-0.090301513671875, 0.4190945625305176, 0.4999980926513672, 0.39632707834243774, 0, -0.9181094169616699, -1.0944717132588266e-07, 1, -4.7245869438938826e-08, 0.9181094169616699, 5.960464477539063e-08, 0.39632707834243774)
                                    CreateGrabLine:FireServer(tgtRoot, grabCFrame)
                                    tgtRoot.CFrame = myRoot.CFrame * CFrame.new(offsetX, offsetY, offsetZ)
                                    tgtRoot.AssemblyLinearVelocity = Vector3.zero
                                    tgtRoot.AssemblyAngularVelocity = Vector3.zero
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                    DestroyGrabLine:FireServer(tgtRoot)
                                end)
                                task.wait(0.01)
                            end
                        else
                            local originalCFrame = myRoot.CFrame
                            pcall(function()
                                myRoot.CFrame = tgtRoot.CFrame * CFrame.new(-2, 0, 0)
                                myRoot.AssemblyLinearVelocity = Vector3.zero
                            end)

                            while getgenv().KickLoop2Active and tgtHead and tgtHead.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then
                                            isMine = true
                                        end
                                    end)
                                end
                                if isMine then break end
                                
                                pcall(function()
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                end)
                                task.wait(0.01)
                            end

                            if myRoot and getgenv().KickLoop2Active then
                                pcall(function()
                                    myRoot.CFrame = originalCFrame
                                end)
                            end

                            while getgenv().KickLoop2Active and tgtRoot and tgtRoot.Parent and myRoot and myRoot.Parent and tgtHum.Health > 0 do
                                local partOwner = tgtHead:FindFirstChild("PartOwner")
                                local isMine = false
                                if partOwner then
                                    pcall(function()
                                        if tostring(partOwner.Value) == plr.Name or partOwner.Value == plr then isMine = true end
                                    end)
                                end
                                if not isMine then break end

                                pcall(function()
                                    local grabCFrame = CFrame.new(-0.090301513671875, 0.4190945625305176, 0.4999980926513672, 0.39632707834243774, 0, -0.9181094169616699, -1.0944717132588266e-07, 1, -4.7245869438938826e-08, 0.9181094169616699, 5.960464477539063e-08, 0.39632707834243774)
                                    CreateGrabLine:FireServer(tgtRoot, grabCFrame)
                                    tgtRoot.CFrame = myRoot.CFrame * CFrame.new(offsetX, offsetY, offsetZ)
                                    tgtRoot.AssemblyLinearVelocity = Vector3.zero
                                    tgtRoot.AssemblyAngularVelocity = Vector3.zero
                                    SetNetworkOwner:FireServer(tgtRoot, CFrame.lookAt(myRoot.Position, tgtRoot.Position))
                                    DestroyGrabLine:FireServer(tgtRoot)
                                end)
                                task.wait(0.01)
                            end
                        end
                    end
                    task.wait(0.01)
                end
            end)
        end
    end
})

-- [ Loop Ragdoll ]
LeftBox:AddToggle("LoopRagdollToggle", {
    Text = "Loop Ragdoll (단독 사용)",
    Default = false,
    Callback = function(v)
        getgenv().LoopRagdollActive = v
        if v then
            Notify("✅ Ragdoll Loop", "래그돌 루프 활성화 중...", 3)
            task.spawn(function()
                while getgenv().LoopRagdollActive do
                    task.wait(0.02)
                    if not selectedTargetName then continue end
                    
                    local targetPlayer = Players:FindFirstChild(selectedTargetName)
                    local targetChar = targetPlayer and targetPlayer.Character
                    local targetHrp = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
                    if not targetHrp or not targetChar:FindFirstChild("Humanoid") then continue end

                    local desk = inv:FindFirstChild("RagdollGrab")
                    
                    if not desk then
                        local spawnRemote = rs:FindFirstChild("MenuToys") and rs.MenuToys:FindFirstChild("SpawnToyRemoteFunction")
                        if spawnRemote then
                            pcall(function() spawnRemote:InvokeServer("PalletLightBrown", targetHrp.CFrame, targetHrp.Position) end)
                            task.wait(0.5)
                            for _, item in pairs(inv:GetChildren()) do
                                if item.Name == "PalletLightBrown" then item.Name = "RagdollGrab" desk = item break end
                            end
                        end
                    end

                    if desk then
                        pcall(function()
                            local myChar = plr.Character
                            if myChar then
                                for _, part in pairs(desk:GetDescendants()) do
                                    if part:IsA("BasePart") then
                                        part.CanCollide = true
                                        part.Massless = false
                                        
                                        if not part:FindFirstChild("LocalNoCollide") then
                                            local folder = Instance.new("Folder", part)
                                            folder.Name = "LocalNoCollide"
                                            for _, myPart in pairs(myChar:GetDescendants()) do
                                                if myPart:IsA("BasePart") then
                                                    local nc = Instance.new("NoCollisionConstraint")
                                                    nc.Part0 = part
                                                    nc.Part1 = myPart
                                                    nc.Parent = folder
                                                end
                                            end
                                        end
                                    end
                                end
                            end
                        end)

                        local soundPart = desk:FindFirstChild("SoundPart")
                        if soundPart then
                            pcall(function()
                                GrabEvents.SetNetworkOwner:FireServer(soundPart, targetHrp.CFrame)
                                soundPart.CFrame = targetHrp.CFrame
                                
                                local bp = soundPart:FindFirstChildOfClass("BodyPosition") or Instance.new("BodyPosition", soundPart)
                                bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                                bp.P = 1000000
                                bp.D = 5000
                                bp.Position = targetHrp.Position
                                
                                targetChar.Humanoid.PlatformStand = true
                            end)
                        else
                            local d = inv:FindFirstChild("RagdollGrab")
                            if d then pcall(function() rs.MenuToys.DestroyToy:FireServer(d) end) end
                        end
                    end
                end
            end)
        else
            Notify("⚠️ Ragdoll Loop", "래그돌 루프 종료", 3)
            local d = inv:FindFirstChild("RagdollGrab")
            if d then pcall(function() rs.MenuToys.DestroyToy:FireServer(d) end) end
        end
    end
})

-- [ Void Ragdoll ]
LeftBox:AddToggle("KickRagdollFlicker", {
    Text = "공허 래그돌 (타격 텔레포트)",
    Default = false,
    Callback = function(v)
        _G.RGB_Toggle = v
        
        if v then
            if _G.RGB_State == "on" or _G.RGB_State == "starting" then
                Notify("⚠️ Void Ragdoll", "이미 작동 중입니다!", 3)
                return
            end
            
            _G.RGB_State = "starting"
            Notify("✅ Void Ragdoll", "물리 타격 루프 시작", 3)
            
            task.spawn(function()
                _G.RGB_State = "on"
                
                while _G.RGB_Toggle do
                    task.wait(0.03)
                    if not selectedTargetName then continue end
                    
                    local targetPlayer = Players:FindFirstChild(selectedTargetName)
                    local targetChar = targetPlayer and targetPlayer.Character
                    local targetHrp = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
                    local targetHum = targetChar and targetChar:FindFirstChild("Humanoid")
                    
                    if not targetHrp or not targetHum or targetHum.Health <= 0 then continue end
                    
                    local desk = inv:FindFirstChild("RagdollGrab")
                    
                    if not desk then
                        local spawnRemote = rs:FindFirstChild("MenuToys") and rs.MenuToys:FindFirstChild("SpawnToyRemoteFunction")
                        if spawnRemote then
                            pcall(function() spawnRemote:InvokeServer("PalletLightBrown", targetHrp.CFrame, targetHrp.Position) end)
                            task.wait(0.3)
                            for _, item in pairs(inv:GetChildren()) do
                                if item.Name == "PalletLightBrown" then 
                                    item.Name = "RagdollGrab" 
                                    desk = item 
                                    break 
                                end
                            end
                        end
                    end
                    
                    if desk then
                        pcall(function()
                            local myChar = plr.Character
                            if myChar then
                                for _, part in pairs(desk:GetDescendants()) do
                                    if part:IsA("BasePart") then
                                        part.CanCollide = true 
                                        part.Massless = false 
                                        
                                        if not part:FindFirstChild("LocalNoCollide") then
                                            local folder = Instance.new("Folder", part)
                                            folder.Name = "LocalNoCollide"
                                            for _, myPart in pairs(myChar:GetDescendants()) do
                                                if myPart:IsA("BasePart") then
                                                    local nc = Instance.new("NoCollisionConstraint")
                                                    nc.Part0 = part
                                                    nc.Part1 = myPart
                                                    nc.Parent = folder
                                                end
                                            end
                                        end
                                    end
                                end
                            end
                        end)

                        local soundPart = desk:FindFirstChild("SoundPart")
                        if soundPart then
                            local bp = soundPart:FindFirstChildOfClass("BodyPosition") or Instance.new("BodyPosition", soundPart)
                            bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                            bp.P = 1000000
                            bp.D = 5000
                            
                            local isRagdolled = false
                            local ragdollVal = targetHum:FindFirstChild("Ragdolled") or targetChar:FindFirstChild("Ragdolled")
                            if ragdollVal and (ragdollVal:IsA("BoolValue") or ragdollVal:IsA("ValueObject")) then
                                isRagdolled = ragdollVal.Value
                            end
                            if targetHum.PlatformStand or targetHum:GetState() == Enum.HumanoidStateType.Physics then
                                isRagdolled = true
                            end
                            
                            if not isRagdolled then
                                pcall(function()
                                    GrabEvents.SetNetworkOwner:FireServer(soundPart, targetHrp.CFrame)
                                    soundPart.CFrame = targetHrp.CFrame * CFrame.new(0, 3, 0)
                                    bp.Position = targetHrp.Position
                                    soundPart.AssemblyLinearVelocity = Vector3.new(0, -250, 0)
                                end)
                                task.wait(0.15) 
                            else
                                pcall(function()
                                    local fixedHoldPos = Vector3.new(targetHrp.Position.X + 50, 9999, targetHrp.Position.Z + 50)
                                    GrabEvents.SetNetworkOwner:FireServer(soundPart, CFrame.new(fixedHoldPos))
                                    soundPart.CFrame = CFrame.new(fixedHoldPos)
                                    bp.Position = fixedHoldPos
                                    soundPart.AssemblyLinearVelocity = Vector3.zero
                                    soundPart.AssemblyAngularVelocity = Vector3.zero
                                end)
                                task.wait(0.03)
                            end
                        else
                            pcall(function() rs.MenuToys.DestroyToy:FireServer(desk) end)
                        end
                    end
                end
                
                _G.RGB_State = "off"
            end)
        else
            Notify("⚠️ Void Ragdoll", "기능 종료", 3)
            
            local deskToRemove = inv:FindFirstChild("RagdollGrab")
            if deskToRemove then
                local destroyRemote = rs:FindFirstChild("MenuToys") and rs.MenuToys:FindFirstChild("DestroyToy")
                if destroyRemote then 
                    pcall(function() destroyRemote:FireServer(deskToRemove) end) 
                end
            end
        end
    end
})

-- [ 대상 선택 및 드롭다운 ]
local TargetDropdown = LeftBox:AddDropdown("TargetDropdown", {
    Values = {},
    Text = "대상 선택",
    Callback = function(v)
        selectedTargetName = string.match(v, "^(.-)%s*%[") or v
    end
})

local function refreshPlayers()
    local list = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= plr then
            table.insert(list, p.Name .. " [ " .. p.DisplayName .. " ]")
        end
    end
    if #list == 0 then table.insert(list, "플레이어 없음") end
    TargetDropdown:SetValues(list)
end

Players.PlayerAdded:Connect(refreshPlayers)
Players.PlayerRemoving:Connect(refreshPlayers)
refreshPlayers()

RightBox:AddSlider("OffsetX", {Text = "X 오프셋", Default = 0, Min = -50, Max = 50, Rounding = 1, Callback = function(v) offsetX = v end})
RightBox:AddSlider("OffsetY", {Text = "Y 오프셋", Default = 15, Min = -50, Max = 50, Rounding = 1, Callback = function(v) offsetY = v end})
RightBox:AddSlider("OffsetZ", {Text = "Z 오프셋", Default = 0, Min = -50, Max = 50, Rounding = 1, Callback = function(v) offsetZ = v end})
