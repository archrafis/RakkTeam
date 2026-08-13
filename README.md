-- ==========================================
-- LOAD RAYFIELD
-- ==========================================
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- ==========================================
-- CREATE WINDOW
-- ==========================================
local Window = Rayfield:CreateWindow({
   Name = "RakkTeam",
   LoadingTitle = "RakkTeam",
   LoadingSubtitle = "Loading...",
   ConfigurationSaving = {
      Enabled = false,
      FolderName = "RakkTeam",
      FileName = "Config"
   },
   KeySystem = false,
   KeySettings = {
      Title = "Key System",
      Subtitle = "Enter key",
      Note = "Join discord to get key",
      FileName = "Key",
      SaveKey = true,
      GrabKeyFromSite = false,
      Key = ""
   }
})

-- ==========================================
-- CREATE TABS
-- ==========================================
local AimbotTab = Window:CreateTab("Aimbot", 4483362458)
local ESPTab = Window:CreateTab("ESP", 4483362458)
local MiscTab = Window:CreateTab("Misc", 4483362458)

-- ==========================================
-- SERVICES
-- ==========================================
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local Camera = Workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ==========================================
-- UTILITY
-- ==========================================
local function clamp(v, a, b) 
    if v < a then return a elseif v > b then return b else return v end 
end

-- ==========================================
-- STATE & SETTINGS
-- ==========================================
local State = {
    ESP = false,
    ESP_TeamCheck = false,
    ESP_Box = false,
    ESP_Name = false,
    ESP_Distance = false,
    Aimbot = false,
    AimTeamCheck = false,
}

local Settings = {
    AimFOV = 200,
    AimDist = 1200,
    AimSmooth = 25,
}

-- ==========================================
-- DRAWING AVAILABILITY
-- ==========================================
local HAS_DRAWING = pcall(function() return Drawing end)

-- ==========================================
-- HIGHLIGHTS ESP
-- ==========================================
local highlights = {}

local function ensureHighlightForPlayer(p)
    if highlights[p] and highlights[p].Instance and highlights[p].Instance.Parent then return end
    if not p.Character then return end
    
    local hl = Instance.new("Highlight")
    hl.Name = "RakkESP_Highlight_" .. p.Name
    hl.Adornee = p.Character
    hl.FillColor = Color3.fromRGB(255, 100, 100)
    hl.OutlineColor = Color3.fromRGB(255, 255, 255)
    hl.FillTransparency = 0.6
    hl.Enabled = false
    
    local success
    pcall(function()
        hl.Parent = game.CoreGui
        success = true
    end)
    if not success then
        pcall(function() hl.Parent = workspace end)
    end
    
    highlights[p] = {Instance = hl}
end

local function removeHighlightForPlayer(p)
    local data = highlights[p]
    if data and data.Instance then
        pcall(function() data.Instance:Destroy() end)
    end
    highlights[p] = nil
end

local function updateHighlightsState()
    for p, data in pairs(highlights) do
        if data and data.Instance then
            if p and p.Character then
                data.Instance.Adornee = p.Character
            end
            local ok = p and p.Character and (not State.ESP_TeamCheck or (p.Team ~= LocalPlayer.Team))
            data.Instance.Enabled = State.ESP and ok and p ~= LocalPlayer
        end
    end
end

-- ==========================================
-- DRAWING-BASED ESP (Box/Name/Distance)
-- ==========================================
local drawingObjects = {}

local function createDrawingForPlayer(plr)
    if not HAS_DRAWING then return end
    if drawingObjects[plr] then return end
    
    local objs = {}
    objs.box = Drawing.new("Square")
    objs.box.Filled = false
    objs.box.Thickness = 2
    objs.box.Transparency = 1
    
    objs.name = Drawing.new("Text")
    objs.name.Size = 16
    objs.name.Center = true
    objs.name.Outline = true
    
    objs.dist = Drawing.new("Text")
    objs.dist.Size = 14
    objs.dist.Center = true
    objs.dist.Outline = true
    
    drawingObjects[plr] = objs
end

local function removeDrawingForPlayer(plr)
    local o = drawingObjects[plr]
    if not o then return end
    for _, v in pairs(o) do
        pcall(function() v:Remove() end)
    end
    drawingObjects[plr] = nil
end

local function worldToViewportPoint(pos)
    local p, onScreen = Camera:WorldToViewportPoint(pos)
    return Vector2.new(p.X, p.Y), onScreen, p.Z
end

-- ==========================================
-- AIMBOT (SAME AS ORIGINAL)
-- ==========================================
local function makeRayParams()
    local params = RaycastParams.new()
    params.FilterDescendantsInstances = {LocalPlayer.Character}
    params.FilterType = Enum.RaycastFilterType.Blacklist
    params.IgnoreWater = true
    return params
end

local function findClosestEnemy()
    local closest = nil
    local shortest = Settings.AimFOV
    local params = makeRayParams()
    
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("Head") and plr.Character:FindFirstChild("Humanoid") and plr.Character.Humanoid.Health > 0 then
            if (not State.AimTeamCheck) or (not plr.Team) or (not LocalPlayer.Team) or (plr.Team ~= LocalPlayer.Team) then
                local head = plr.Character.Head
                local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
                
                if onScreen then
                    local dist2D = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                    
                    if dist2D < shortest then
                        local worldDist = (head.Position - Camera.CFrame.Position).Magnitude
                        
                        if worldDist <= Settings.AimDist then
                            local ray = Workspace:Raycast(Camera.CFrame.Position, (head.Position - Camera.CFrame.Position).Unit * Settings.AimDist, params)
                            
                            if ray and ray.Instance and ray.Instance:IsDescendantOf(plr.Character) then
                                shortest = dist2D
                                closest = plr
                            end
                        end
                    end
                end
            end
        end
    end
    
    return closest
end

-- Aimbot loop
spawn(function()
    while true do
        if State.Aimbot then
            local target = findClosestEnemy()
            
            if target and target.Character and target.Character:FindFirstChild("Head") then
                local headPos = target.Character.Head.Position
                local desired = CFrame.new(Camera.CFrame.Position, headPos)
                local aimSpeed = clamp((Settings.AimSmooth/100), 0.01, 1)
                Camera.CFrame = Camera.CFrame:Lerp(desired, aimSpeed)
            else
                task.wait(0.03)
            end
        else
            task.wait(0.08)
        end
        
        task.wait()
    end
end)

-- ==========================================
-- CONFIGURE AIMBOT TAB
-- ==========================================

AimbotTab:CreateToggle({
   Name = "Enable Aimbot",
   CurrentValue = false,
   Flag = "aimbot_toggle",
   Callback = function(Value)
       State.Aimbot = Value
       if Value then
           print("✅ Aimbot ENABLED!")
       else
           print("❌ Aimbot DISABLED!")
       end
   end,
})

AimbotTab:CreateToggle({
   Name = "Team Check",
   CurrentValue = false,
   Flag = "aim_team_check",
   Callback = function(Value)
       State.AimTeamCheck = Value
   end,
})

AimbotTab:CreateSlider({
   Name = "FOV Radius",
   Range = {50, 500},
   Increment = 10,
   Suffix = "px",
   CurrentValue = 200,
   Flag = "aim_fov",
   Callback = function(Value)
       Settings.AimFOV = Value
   end,
})

AimbotTab:CreateSlider({
   Name = "Distance",
   Range = {100, 2000},
   Increment = 50,
   Suffix = " studs",
   CurrentValue = 1200,
   Flag = "aim_dist",
   Callback = function(Value)
       Settings.AimDist = Value
   end,
})

AimbotTab:CreateSlider({
   Name = "Smoothness",
   Range = {1, 100},
   Increment = 1,
   Suffix = "%",
   CurrentValue = 25,
   Flag = "aim_smooth",
   Callback = function(Value)
       Settings.AimSmooth = Value
   end,
})

-- ==========================================
-- CONFIGURE ESP TAB
-- ==========================================

ESPTab:CreateToggle({
   Name = "Enable ESP",
   CurrentValue = false,
   Flag = "esp_toggle",
   Callback = function(Value)
       State.ESP = Value
       updateHighlightsState()
   end,
})

ESPTab:CreateToggle({
   Name = "Team Check",
   CurrentValue = false,
   Flag = "esp_team_check",
   Callback = function(Value)
       State.ESP_TeamCheck = Value
       updateHighlightsState()
   end,
})

ESPTab:CreateToggle({
   Name = "Box ESP",
   CurrentValue = false,
   Flag = "esp_box",
   Callback = function(Value)
       State.ESP_Box = Value
   end,
})

ESPTab:CreateToggle({
   Name = "Name ESP",
   CurrentValue = false,
   Flag = "esp_name",
   Callback = function(Value)
       State.ESP_Name = Value
   end,
})

ESPTab:CreateToggle({
   Name = "Distance ESP",
   CurrentValue = false,
   Flag = "esp_distance",
   Callback = function(Value)
       State.ESP_Distance = Value
   end,
})

-- ==========================================
-- MISC TAB
-- ==========================================
MiscTab:CreateLabel("No options yet", Color3.new(0.7, 0.7, 0.7))

-- ==========================================
-- PLAYER CONNECTIONS
-- ==========================================
Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        task.wait(1)
        ensureHighlightForPlayer(p)
        updateHighlightsState()
    end)
    task.delay(0.2, function() ensureHighlightForPlayer(p) end)
end)

Players.PlayerRemoving:Connect(function(p)
    removeHighlightForPlayer(p)
    removeDrawingForPlayer(p)
end)

for _, p in ipairs(Players:GetPlayers()) do
    ensureHighlightForPlayer(p)
end

-- ==========================================
-- ESP UPDATE LOOP
-- ==========================================
RunService.RenderStepped:Connect(function()
    pcall(updateHighlightsState)
    
    for _, plr in pairs(Players:GetPlayers()) do
        if plr == LocalPlayer then
            removeDrawingForPlayer(plr)
        else
            local char = plr.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            
            if char and hrp and char:FindFirstChild("Humanoid") and char.Humanoid.Health > 0 then
                local okTeam = (not State.ESP_TeamCheck) or (plr.Team ~= LocalPlayer.Team)
                
                if State.ESP and okTeam then
                    if HAS_DRAWING and State.ESP_Box then
                        createDrawingForPlayer(plr)
                        local objs = drawingObjects[plr]
                        
                        if objs then
                            local rootPos = hrp.Position
                            local topPos = rootPos + Vector3.new(0, 2, 0)
                            local bottomPos = rootPos - Vector3.new(0, 2, 0)
                            local vpTop, topOn = worldToViewportPoint(topPos)
                            local vpBottom, bottomOn = worldToViewportPoint(bottomPos)
                            
                            if topOn or bottomOn then
                                local height = math.abs(vpTop.Y - vpBottom.Y)
                                local width = math.clamp(height / 2.2, 20, 200)
                                local center = (vpTop + vpBottom) / 2
                                
                                objs.box.Visible = true
                                objs.box.Size = Vector2.new(width, height)
                                objs.box.Position = center - (objs.box.Size / 2)
                                
                                local color = Color3.new(1, 0, 0)
                                if LocalPlayer.Team and plr.Team and plr.Team == LocalPlayer.Team then 
                                    color = Color3.new(0, 1, 0) 
                                end
                                objs.box.Color = color
                                
                                if State.ESP_Name then
                                    objs.name.Visible = true
                                    objs.name.Text = plr.Name
                                    objs.name.Position = Vector2.new(center.X, center.Y - height/2 - 14)
                                    objs.name.Color = color
                                else
                                    objs.name.Visible = false
                                end
                                
                                if State.ESP_Distance then
                                    local dist = math.floor((LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and (LocalPlayer.Character.HumanoidRootPart.Position - rootPos).Magnitude) or 0)
                                    objs.dist.Visible = true
                                    objs.dist.Text = tostring(dist) .. "m"
                                    objs.dist.Position = Vector2.new(center.X, center.Y + height/2 + 2)
                                    objs.dist.Color = color
                                else
                                    objs.dist.Visible = false
                                end
                            else
                                objs.box.Visible = false
                                objs.name.Visible = false
                                objs.dist.Visible = false
                            end
                        end
                    else
                        removeDrawingForPlayer(plr)
                    end
                else
                    removeDrawingForPlayer(plr)
                end
            else
                removeDrawingForPlayer(plr)
            end
        end
    end
end)

print("✅ RakkTeam loaded successfully!")
print("📋 Aimbot + ESP ready!")
