print("By qustuqen")

local player = game.Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

local key = Enum.KeyCode.RightControl
local ExpanderKey = Enum.KeyCode.RightAlt

for i=1, 20 do
  print("Right control = WallHack")
  print("Right alt = Hitbox Expander")
end

UserInputService.InputBegan:Connect(function(input)
  if  input.KeyCode == key then
    for _, Players in ipairs(workspace:GetChildren()) do
      if Players:IsA("Model") then
        if Players.Name == "Molotov" then
          print("Molotov")
        else
          if Players:FindFirstChild("Head") then
            local Head = Players.Head

            local highlight = Instance.new("Highlight", Head)
            highlight.FillTransparency = 0.8
          end
        
        end
      end
    end
  end
  
  if input.KeyCode == ExpanderKey then
    for _, Players in ipairs(workspace:GetChildren()) do
      if Players:IsA("Model") then
        if Players.Name == "Molotov" then
          print("Molotov")
        else
          if Players:FindFirstChild("Head") then
            local Head = Players.Head

            Head.Size = Vector3.new(20,20,20)
            Head.Massless = true
            Head.Transparency = 0.5
          end
        end
        
      end
    end

  end
end)
