local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local LogService = game:GetService("LogService")

local LocalPlayer = Players.LocalPlayer or Players.PlayerAdded:Wait()
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui", 10)

if not PlayerGui then
	return
end

local function safeRead(path)
	local ok, result = pcall(function()
		if readfile then return readfile(path) end
		return nil
	end)
	return (ok and type(result) == "string") and result or nil
end

local function safeWrite(path, data)
	pcall(function()
		if writefile then writefile(path, data) end
	end)
end

local function getClipboardContent()
	local ok, result = pcall(function()
		if getclipboard then return getclipboard() end
		return ""
	end)
	return (ok and type(result) == "string") and result or ""
end

local function setClipboardContent(text)
	pcall(function()
		if setclipboard then setclipboard(text) end
	end)
end

local function getTargetGuiParent()
	local ok, result = pcall(function()
		if gethui then return gethui() end
	end)
	return (ok and result) or PlayerGui
end

local function loadImageFromUrl(url)
	if type(url) ~= "string" or url == "" then return "" end
	local assetId = ""
	pcall(function()
		if getcustomasset and writefile then
			local body = game:HttpGet(url)
			if type(body) == "string" and #body > 0 then
				local fileName = "SodiumSB_"
					.. tostring(math.abs(tonumber(tostring(url):len()) or 0))
					.. "_" .. tostring(os.clock()):gsub("%.", "") .. ".png"
				writefile(fileName, body)
				assetId = getcustomasset(fileName)
			end
		end
	end)
	return assetId
end

local function setFpsCap(val)
	pcall(function()
		if setfpscap then setfpscap(val) end
	end)
end

local savedSettings = {
	BlurSize = 18,
	OverlayTransparency = 0.45,
	GlassTransparency = 0.68,
	ShowBackgroundLogo = true,
	AutoJump = false,
	WalkSpeed = 16,
	JumpPower = 50,
	FPSCap = 60,
}

local SAVE_FILE_TABS = "SodiumUI_Tabs.json"
local SAVE_FILE_SETTINGS = "SodiumUI_Settings.json"

pcall(function()
	local raw = safeRead(SAVE_FILE_SETTINGS)
	if raw and #raw < 50000 then
		local decoded = HttpService:JSONDecode(raw)
		if type(decoded) == "table" then
			for k, v in pairs(decoded) do
				if savedSettings[k] ~= nil then
					savedSettings[k] = v
				end
			end
		end
	end
end)

local function saveSettingsState()
	safeWrite(SAVE_FILE_SETTINGS, HttpService:JSONEncode(savedSettings))
end

pcall(function()
	local BlurEffect = Lighting:FindFirstChild("SodiumBlur")
	if not BlurEffect then
		BlurEffect = Instance.new("BlurEffect")
		BlurEffect.Name = "SodiumBlur"
		BlurEffect.Size = savedSettings.BlurSize
		BlurEffect.Parent = Lighting
	else
		BlurEffect.Size = savedSettings.BlurSize
	end
end)

local guiParent = getTargetGuiParent()

pcall(function()
	if guiParent:FindFirstChild("SodiumUI") then guiParent.SodiumUI:Destroy() end
	if PlayerGui:FindFirstChild("SodiumUI") then PlayerGui.SodiumUI:Destroy() end
end)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SodiumUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.DisplayOrder = 999999
ScreenGui.Parent = guiParent

local NEW_TAB_TEMPLATE = [[print("sodium - best android exec")
--all official links is https://getsodium.surge.sh
--discord is https://discord.gg/RBY4YkzqtP]]

local function ensureLuaExtension(name)
	local cleaned = tostring(name or ""):gsub("^%s+", ""):gsub("%s+$", "")
	if cleaned == "" then return "script.lua" end
	cleaned = cleaned:gsub("%.lua$", "")
	if cleaned == "" then return "script.lua" end
	return cleaned .. ".lua"
end

local glassTrackedObjects = {}

local function applyWhiteLiquidGlass(instance, cornerRadius, bgTransparency, gradRotation)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = cornerRadius or UDim.new(0, 10)
	corner.Parent = instance

	if instance:IsA("GuiObject") then
		instance.BackgroundColor3 = Color3.fromRGB(245, 248, 255)
		local targetAlpha = bgTransparency or savedSettings.GlassTransparency
		instance.BackgroundTransparency = targetAlpha

		local grad = Instance.new("UIGradient")
		grad.Rotation = gradRotation or 135
		grad.Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
			ColorSequenceKeypoint.new(0.5, ColorSequenceKeypoint.new(0.5, Color3.fromRGB(235, 240, 250)).Value),
			ColorSequenceKeypoint.new(1, Color3.fromRGB(195, 205, 225))
		})
		grad.Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0.12),
			NumberSequenceKeypoint.new(0.55, 0.42),
			NumberSequenceKeypoint.new(1, 0.72)
		})
		grad.Parent = instance

		table.insert(glassTrackedObjects, {
			Obj = instance,
			Offset = targetAlpha - 0.68
		})
	end
end

local function refreshGlassTransparency()
	local base = savedSettings.GlassTransparency
	for i = #glassTrackedObjects, 1, -1 do
		local entry = glassTrackedObjects[i]
		if entry.Obj and entry.Obj.Parent then
			entry.Obj.BackgroundTransparency = math.clamp(base + entry.Offset, 0.05, 0.95)
		else
			table.remove(glassTrackedObjects, i)
		end
	end
end

local DarkOverlay = Instance.new("Frame")
DarkOverlay.Name = "DarkOverlay"
DarkOverlay.Size = UDim2.new(1, 0, 1, 0)
DarkOverlay.BackgroundColor3 = Color3.fromRGB(16, 20, 28)
DarkOverlay.BackgroundTransparency = 1
DarkOverlay.BorderSizePixel = 0
DarkOverlay.Parent = ScreenGui

local ToggleButton = Instance.new("ImageButton")
ToggleButton.Name = "ToggleButton"
ToggleButton.Size = UDim2.new(0, 44, 0, 44)
ToggleButton.AnchorPoint = Vector2.new(0.5, 0)
ToggleButton.Position = UDim2.new(0.5, 0, 0, 18)
ToggleButton.Image = "rbxassetid://128721489639653"
ToggleButton.ImageColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.ScaleType = Enum.ScaleType.Fit
ToggleButton.BorderSizePixel = 0
ToggleButton.Visible = false
ToggleButton.ZIndex = 99999
ToggleButton.Parent = ScreenGui
applyWhiteLiquidGlass(ToggleButton, UDim.new(1, 0), 0.62, 135)

local BottomBubble = Instance.new("Frame")
BottomBubble.Name = "BottomBubble"
BottomBubble.Size = UDim2.new(0, 0, 0, 26)
BottomBubble.AutomaticSize = Enum.AutomaticSize.X
BottomBubble.AnchorPoint = Vector2.new(0.5, 0)
BottomBubble.BackgroundTransparency = 1
BottomBubble.BorderSizePixel = 0
BottomBubble.Visible = false
BottomBubble.ZIndex = 9999
BottomBubble.Parent = ScreenGui
applyWhiteLiquidGlass(BottomBubble, UDim.new(1, 0), 0.62, 135)

local BubbleText = Instance.new("TextLabel")
BubbleText.Name = "Label"
BubbleText.Size = UDim2.new(0, 0, 1, 0)
BubbleText.AutomaticSize = Enum.AutomaticSize.X
BubbleText.BackgroundTransparency = 1
BubbleText.Position = UDim2.new(0, 10, 0, 0)
BubbleText.TextColor3 = Color3.fromRGB(255, 255, 255)
BubbleText.TextTransparency = 1
BubbleText.TextSize = 10
BubbleText.Font = Enum.Font.GothamMedium
BubbleText.ZIndex = 10000
BubbleText.Parent = BottomBubble

local activeConnection = nil
local currentTween = nil

local function showBubble(btn, text)
	BubbleText.Text = text
	BottomBubble.Visible = true

	if activeConnection then activeConnection:Disconnect() end
	if currentTween then currentTween:Cancel() end

	currentTween = TweenService:Create(BottomBubble, TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		BackgroundTransparency = 0.62
	})
	TweenService:Create(BubbleText, TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		TextTransparency = 0
	}):Play()
	currentTween:Play()

	activeConnection = RunService.RenderStepped:Connect(function()
		if btn and btn.Parent then
			local absPos = btn.AbsolutePosition
			local absSize = btn.AbsoluteSize
			BottomBubble.Position = UDim2.new(0, absPos.X + (absSize.X / 2), 0, absPos.Y + absSize.Y + 6)
		else
			BottomBubble.Visible = false
			if activeConnection then
				activeConnection:Disconnect()
				activeConnection = nil
			end
		end
	end)
end

local function hideBubble()
	if currentTween then currentTween:Cancel() end

	currentTween = TweenService:Create(BottomBubble, TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
		BackgroundTransparency = 1
	})
	local fadeText = TweenService:Create(BubbleText, TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
		TextTransparency = 1
	})
	fadeText:Play()
	currentTween:Play()

	fadeText.Completed:Connect(function()
		if BottomBubble.BackgroundTransparency >= 0.99 then
			BottomBubble.Visible = false
		end
	end)

	if activeConnection then
		activeConnection:Disconnect()
		activeConnection = nil
	end
end

local tabsData = {
	{ Name = "script.lua", Content = NEW_TAB_TEMPLATE }
}
local currentTabIndex = 1

pcall(function()
	local rawData = safeRead(SAVE_FILE_TABS)
	if rawData and #rawData < 500000 then
		local decoded = HttpService:JSONDecode(rawData)
		if type(decoded) == "table" and #decoded > 0 then
			for _, entry in ipairs(decoded) do
				entry.Name = ensureLuaExtension(entry.Name)
			end
			tabsData = decoded
		end
	end
end)

local function saveState()
	pcall(function()
		if tabsData[currentTabIndex] and #tabsData[currentTabIndex].Content > 200000 then
			return
		end
		safeWrite(SAVE_FILE_TABS, HttpService:JSONEncode(tabsData))
	end)
end

local MainContainer = Instance.new("Frame")
MainContainer.Name = "MainContainer"
MainContainer.Size = UDim2.new(0, 480, 0, 260)
MainContainer.Position = UDim2.new(0.5, 0, 1.5, 0)
MainContainer.AnchorPoint = Vector2.new(0.5, 0.5)
MainContainer.BackgroundTransparency = 1
MainContainer.BorderSizePixel = 0
MainContainer.Parent = ScreenGui

local pillHeight = 36
local navSlotSize = 32
local navSlotGap = 6
local navCount = 4
local pillWidth = (navCount * navSlotSize) + ((navCount - 1) * navSlotGap) + 8

local PillTopBar = Instance.new("Frame")
PillTopBar.Name = "PillTopBar"
PillTopBar.Size = UDim2.new(0, pillWidth, 0, pillHeight)
PillTopBar.Position = UDim2.new(0.5, -25, 0, -42)
PillTopBar.AnchorPoint = Vector2.new(0.5, 0)
PillTopBar.BorderSizePixel = 0
PillTopBar.ZIndex = 50
PillTopBar.Parent = MainContainer
applyWhiteLiquidGlass(PillTopBar, UDim.new(1, 0), 0.64, 135)

local PillRow = Instance.new("Frame")
PillRow.Name = "PillRow"
PillRow.Size = UDim2.new(1, -8, 1, -4)
PillRow.Position = UDim2.new(0, 4, 0, 2)
PillRow.BackgroundTransparency = 1
PillRow.BorderSizePixel = 0
PillRow.ZIndex = 52
PillRow.Parent = PillTopBar

local PillLayout = Instance.new("UIListLayout")
PillLayout.FillDirection = Enum.FillDirection.Horizontal
PillLayout.SortOrder = Enum.SortOrder.LayoutOrder
PillLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
PillLayout.VerticalAlignment = Enum.VerticalAlignment.Center
PillLayout.Padding = UDim.new(0, navSlotGap)
PillLayout.Parent = PillRow

local ActiveCircleHighlight = Instance.new("Frame")
ActiveCircleHighlight.Name = "ActiveCircleHighlight"
ActiveCircleHighlight.Size = UDim2.new(0, navSlotSize, 0, navSlotSize)
ActiveCircleHighlight.AnchorPoint = Vector2.new(0.5, 0.5)
ActiveCircleHighlight.Position = UDim2.new(0, 20, 0.5, 0)
ActiveCircleHighlight.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ActiveCircleHighlight.BackgroundTransparency = 0.05
ActiveCircleHighlight.BorderSizePixel = 0
ActiveCircleHighlight.ZIndex = 51
ActiveCircleHighlight.Parent = PillTopBar

local ActiveCircleCorner = Instance.new("UICorner")
ActiveCircleCorner.CornerRadius = UDim.new(1, 0)
ActiveCircleCorner.Parent = ActiveCircleHighlight

local draggingWindow = false
local windowDragStart = Vector2.zero
local windowStartPos = UDim2.new(0.5, 0, 0.5, 0)

PillTopBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingWindow = true
		windowDragStart = Vector2.new(input.Position.X, input.Position.Y)
		windowStartPos = MainContainer.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if draggingWindow and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = Vector2.new(input.Position.X, input.Position.Y) - windowDragStart
		MainContainer.Position = UDim2.new(
			windowStartPos.X.Scale,
			windowStartPos.X.Offset + delta.X,
			windowStartPos.Y.Scale,
			windowStartPos.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingWindow = false
	end
end)

local LeaveBtn = Instance.new("TextButton")
LeaveBtn.Name = "LeaveBtn"
LeaveBtn.Size = UDim2.new(0, pillHeight, 0, pillHeight)
LeaveBtn.Position = UDim2.new(0.5, 76, 0, -42)
LeaveBtn.AnchorPoint = Vector2.new(0, 0)
LeaveBtn.Text = ""
LeaveBtn.BorderSizePixel = 0
LeaveBtn.ZIndex = 53
LeaveBtn.Parent = MainContainer
applyWhiteLiquidGlass(LeaveBtn, UDim.new(1, 0), 0.6, 135)
LeaveBtn.BackgroundColor3 = Color3.fromRGB(255, 195, 205)

local LeaveIcon = Instance.new("ImageLabel")
LeaveIcon.Size = UDim2.new(0, 14, 0, 14)
LeaveIcon.AnchorPoint = Vector2.new(0.5, 0.5)
LeaveIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
LeaveIcon.BackgroundTransparency = 1
LeaveIcon.Image = "rbxassetid://129430728801761"
LeaveIcon.ImageColor3 = Color3.fromRGB(255, 255, 255)
LeaveIcon.ZIndex = 54
LeaveIcon.Parent = LeaveBtn

local function openSodiumUI()
	ToggleButton.Visible = false

	pcall(function()
		local BlurEffect = Lighting:FindFirstChild("SodiumBlur")
		if not BlurEffect then
			BlurEffect = Instance.new("BlurEffect")
			BlurEffect.Name = "SodiumBlur"
			BlurEffect.Parent = Lighting
		end
		TweenService:Create(BlurEffect, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
			Size = savedSettings.BlurSize
		}):Play()
	end)

	TweenService:Create(DarkOverlay, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		BackgroundTransparency = savedSettings.OverlayTransparency
	}):Play()

	TweenService:Create(MainContainer, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
		Position = UDim2.new(0.5, 0, 0.5, 0)
	}):Play()
end

LeaveBtn.MouseButton1Click:Connect(function()
	task.spawn(function()
		pcall(function()
			local BlurEffect = Lighting:FindFirstChild("SodiumBlur")
			if BlurEffect then
				TweenService:Create(BlurEffect, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
					Size = 0
				}):Play()
			end
		end)

		TweenService:Create(MainContainer, TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
			Position = UDim2.new(0.5, 0, 1.5, 0)
		}):Play()
		TweenService:Create(DarkOverlay, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
			BackgroundTransparency = 1
		}):Play()

		task.wait(0.35)
		ToggleButton.AnchorPoint = Vector2.new(0.5, 0)
		ToggleButton.Position = UDim2.new(0.5, 0, 0, 18)
		ToggleButton.Visible = true
	end)
end)

local draggingToggle = false
local wasDragged = false
local dragStartPos = Vector2.zero
local startGuiPos = UDim2.zero

ToggleButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		draggingToggle = true
		wasDragged = false
		dragStartPos = Vector2.new(input.Position.X, input.Position.Y)
		startGuiPos = ToggleButton.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if draggingToggle and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = Vector2.new(input.Position.X, input.Position.Y) - dragStartPos
		if delta.Magnitude > 5 then
			wasDragged = true
		end
		ToggleButton.Position = UDim2.new(
			startGuiPos.X.Scale,
			startGuiPos.X.Offset + delta.X,
			startGuiPos.Y.Scale,
			startGuiPos.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		if draggingToggle then
			draggingToggle = false
			if not wasDragged then
				openSodiumUI()
			end
		end
	end
end)

local navPages = {
	{ Name = "Editor",   Icon = "rbxassetid://78370135189863" },
	{ Name = "Console",  Icon = "rbxassetid://78467548362841" },
	{ Name = "Cloud",    Icon = "rbxassetid://16149050754" },
	{ Name = "Settings", Icon = "rbxassetid://9405931578" },
}

local navButtons = {}
local pageFrames = {}
local activePageName = "Editor"
local pageSwitchToken = 0
local highlightTween = nil
local pageMoveTween = nil

local PageContainer = Instance.new("Frame")
PageContainer.Name = "PageContainer"
PageContainer.Size = UDim2.new(1, 0, 1, 0)
PageContainer.Position = UDim2.new(0, 0, 0, 0)
PageContainer.BackgroundTransparency = 1
PageContainer.BorderSizePixel = 0
PageContainer.ClipsDescendants = true
PageContainer.Parent = MainContainer

local EditorView = Instance.new("Frame")
EditorView.Name = "EditorView"
EditorView.Size = UDim2.new(1, 0, 1, 0)
EditorView.Position = UDim2.new(0, 0, 0, 0)
EditorView.BackgroundTransparency = 1
EditorView.BorderSizePixel = 0
EditorView.Visible = true
EditorView.Parent = PageContainer
pageFrames["Editor"] = EditorView

local ConsoleView = Instance.new("Frame")
ConsoleView.Name = "ConsoleView"
ConsoleView.Size = UDim2.new(1, 0, 1, 0)
ConsoleView.Position = UDim2.new(0, 0, 0, 0)
ConsoleView.BackgroundTransparency = 1
ConsoleView.BorderSizePixel = 0
ConsoleView.Visible = false
ConsoleView.Parent = PageContainer
pageFrames["Console"] = ConsoleView

local ConsolePanel = Instance.new("Frame")
ConsolePanel.Name = "ConsolePanel"
ConsolePanel.Size = UDim2.new(1, 0, 1, -34)
ConsolePanel.Position = UDim2.new(0, 0, 0, 0)
ConsolePanel.ClipsDescendants = true
ConsolePanel.BorderSizePixel = 0
ConsolePanel.Parent = ConsoleView
applyWhiteLiquidGlass(ConsolePanel, UDim.new(0, 12), 0.7, 145)

local ConsoleScroll = Instance.new("ScrollingFrame")
ConsoleScroll.Name = "ConsoleScroll"
ConsoleScroll.Size = UDim2.new(1, -12, 1, -12)
ConsoleScroll.Position = UDim2.new(0, 6, 0, 6)
ConsoleScroll.BackgroundTransparency = 1
ConsoleScroll.BorderSizePixel = 0
ConsoleScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
ConsoleScroll.AutomaticCanvasSize = Enum.AutomaticSize.XY
ConsoleScroll.ScrollBarThickness = 2
ConsoleScroll.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
ConsoleScroll.Parent = ConsolePanel

local ConsoleLabel = Instance.new("TextLabel")
ConsoleLabel.Size = UDim2.new(1, 0, 0, 0)
ConsoleLabel.AutomaticSize = Enum.AutomaticSize.Y
ConsoleLabel.BackgroundTransparency = 1
ConsoleLabel.Text = ""
ConsoleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
ConsoleLabel.TextSize = 11
ConsoleLabel.Font = Enum.Font.Code
ConsoleLabel.TextXAlignment = Enum.TextXAlignment.Left
ConsoleLabel.TextYAlignment = Enum.TextYAlignment.Top
ConsoleLabel.TextWrapped = true
ConsoleLabel.RichText = true
ConsoleLabel.Parent = ConsoleScroll

local ConsoleActionBar = Instance.new("Frame")
ConsoleActionBar.Name = "ConsoleActionBar"
ConsoleActionBar.Size = UDim2.new(1, 0, 0, 28)
ConsoleActionBar.Position = UDim2.new(0, 0, 1, -28)
ConsoleActionBar.BackgroundTransparency = 1
ConsoleActionBar.BorderSizePixel = 0
ConsoleActionBar.Parent = ConsoleView

local ConsoleActionLayout = Instance.new("UIListLayout")
ConsoleActionLayout.FillDirection = Enum.FillDirection.Horizontal
ConsoleActionLayout.SortOrder = Enum.SortOrder.LayoutOrder
ConsoleActionLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
ConsoleActionLayout.VerticalAlignment = Enum.VerticalAlignment.Center
ConsoleActionLayout.Padding = UDim.new(0, 6)
ConsoleActionLayout.Parent = ConsoleActionBar

local consoleEntries = {}

local function escapeRichText(str)
	return tostring(str or ""):gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;")
end

local function getCurrentTimeStamp()
	local ok, t = pcall(function() return os.date("%H:%M:%S") end)
	if ok and type(t) == "string" and t ~= "" then return t end
	local elapsed = math.floor(workspace.DistributedGameTime)
	local h = math.floor(elapsed / 3600) % 24
	local m = math.floor(elapsed / 60) % 60
	local s = elapsed % 60
	return string.format("%02d:%02d:%02d", h, m, s)
end

local function formatConsoleEntry(entry)
	local safeTime = escapeRichText(entry.time)
	local safeMsg = escapeRichText(entry.message)
	if entry.kind == "WARN" then
		return '<font color="#FFFFFF">' .. safeTime .. ' - </font><font color="#FFE066">[WARN]</font><font color="#FFFFFF">\n' .. safeMsg .. '</font>'
	elseif entry.kind == "ERROR" then
		return '<font color="#FFFFFF">' .. safeTime .. ' - </font><font color="#FF6B6B">[ERROR]\n' .. safeMsg .. '</font>'
	else
		return '<font color="#FFFFFF">' .. safeTime .. ' - </font><font color="#74C0FC">[OUTPUT]</font><font color="#FFFFFF"> ' .. safeMsg .. '</font>'
	end
end

local function formatPlainEntry(entry)
	if entry.kind == "WARN" then
		return entry.time .. " - [WARN]\n" .. entry.message
	elseif entry.kind == "ERROR" then
		return entry.time .. " - [ERROR]\n" .. entry.message
	else
		return entry.time .. " - [OUTPUT] " .. entry.message
	end
end

local function refreshConsoleDisplay()
	local parts = {}
	for _, entry in ipairs(consoleEntries) do
		table.insert(parts, formatConsoleEntry(entry))
	end
	ConsoleLabel.Text = table.concat(parts, "\n")
	task.defer(function()
		ConsoleScroll.CanvasPosition = Vector2.new(0, math.max(0, ConsoleScroll.AbsoluteCanvasSize.Y - ConsoleScroll.AbsoluteWindowSize.Y))
	end)
end

local function pushConsoleLog(messageType, message)
	local kind = "OUTPUT"
	if messageType == Enum.MessageType.MessageWarning then kind = "WARN"
	elseif messageType == Enum.MessageType.MessageError then kind = "ERROR" end
	table.insert(consoleEntries, {
		time = getCurrentTimeStamp(),
		kind = kind,
		message = tostring(message or "")
	})
	if #consoleEntries > 250 then table.remove(consoleEntries, 1) end
	refreshConsoleDisplay()
end

LogService.MessageOut:Connect(function(message, messageType)
	pushConsoleLog(messageType, message)
end)

local ClearConsoleBtn = Instance.new("TextButton")
ClearConsoleBtn.Size = UDim2.new(0.5, -3, 1, 0)
ClearConsoleBtn.Text = "Clear"
ClearConsoleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ClearConsoleBtn.TextSize = 10
ClearConsoleBtn.Font = Enum.Font.GothamBold
ClearConsoleBtn.BorderSizePixel = 0
ClearConsoleBtn.LayoutOrder = 1
ClearConsoleBtn.Parent = ConsoleActionBar
applyWhiteLiquidGlass(ClearConsoleBtn, UDim.new(1, 0), 0.68, 135)

ClearConsoleBtn.MouseButton1Click:Connect(function()
	table.clear(consoleEntries)
	refreshConsoleDisplay()
end)

local CopyConsoleBtn = Instance.new("TextButton")
CopyConsoleBtn.Size = UDim2.new(0.5, -3, 1, 0)
CopyConsoleBtn.Text = "Copy"
CopyConsoleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CopyConsoleBtn.TextSize = 10
CopyConsoleBtn.Font = Enum.Font.GothamBold
CopyConsoleBtn.BorderSizePixel = 0
CopyConsoleBtn.LayoutOrder = 2
CopyConsoleBtn.Parent = ConsoleActionBar
applyWhiteLiquidGlass(CopyConsoleBtn, UDim.new(1, 0), 0.68, 135)

CopyConsoleBtn.MouseButton1Click:Connect(function()
	local plainParts = {}
	for _, entry in ipairs(consoleEntries) do
		table.insert(plainParts, formatPlainEntry(entry))
	end
	setClipboardContent(table.concat(plainParts, "\n"))
end)

local CloudView = Instance.new("Frame")
CloudView.Name = "CloudView"
CloudView.Size = UDim2.new(1, 0, 1, 0)
CloudView.Position = UDim2.new(0, 0, 0, 0)
CloudView.BackgroundTransparency = 1
CloudView.BorderSizePixel = 0
CloudView.Visible = false
CloudView.Parent = PageContainer
pageFrames["Cloud"] = CloudView

local CloudTopBar = Instance.new("Frame")
CloudTopBar.Name = "CloudTopBar"
CloudTopBar.Size = UDim2.new(1, 0, 0, 28)
CloudTopBar.Position = UDim2.new(0, 0, 0, 0)
CloudTopBar.BackgroundTransparency = 1
CloudTopBar.BorderSizePixel = 0
CloudTopBar.ZIndex = 10
CloudTopBar.Parent = CloudView

local CloudSearchBox = Instance.new("TextBox")
CloudSearchBox.Name = "CloudSearchBox"
CloudSearchBox.Size = UDim2.new(1, -66, 1, 0)
CloudSearchBox.Position = UDim2.new(0, 0, 0, 0)
CloudSearchBox.Text = ""
CloudSearchBox.PlaceholderText = "Search ScriptBlox..."
CloudSearchBox.PlaceholderColor3 = Color3.fromRGB(215, 222, 238)
CloudSearchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
CloudSearchBox.TextSize = 10
CloudSearchBox.Font = Enum.Font.GothamMedium
CloudSearchBox.TextXAlignment = Enum.TextXAlignment.Left
CloudSearchBox.ClearTextOnFocus = false
CloudSearchBox.BorderSizePixel = 0
CloudSearchBox.ZIndex = 11
CloudSearchBox.Parent = CloudTopBar
applyWhiteLiquidGlass(CloudSearchBox, UDim.new(1, 0), 0.7, 135)

local CloudSearchPad = Instance.new("UIPadding")
CloudSearchPad.PaddingLeft = UDim.new(0, 10)
CloudSearchPad.PaddingRight = UDim.new(0, 10)
CloudSearchPad.Parent = CloudSearchBox

local CloudSearchBtn = Instance.new("TextButton")
CloudSearchBtn.Name = "CloudSearchBtn"
CloudSearchBtn.Size = UDim2.new(0, 60, 1, 0)
CloudSearchBtn.Position = UDim2.new(1, -60, 0, 0)
CloudSearchBtn.Text = "Search"
CloudSearchBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloudSearchBtn.TextSize = 10
CloudSearchBtn.Font = Enum.Font.GothamBold
CloudSearchBtn.BorderSizePixel = 0
CloudSearchBtn.ZIndex = 11
CloudSearchBtn.Parent = CloudTopBar
applyWhiteLiquidGlass(CloudSearchBtn, UDim.new(1, 0), 0.68, 135)

local CloudScroll = Instance.new("ScrollingFrame")
CloudScroll.Name = "CloudScroll"
CloudScroll.Size = UDim2.new(1, 0, 1, -34)
CloudScroll.Position = UDim2.new(0, 0, 0, 34)
CloudScroll.BackgroundTransparency = 1
CloudScroll.BorderSizePixel = 0
CloudScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
CloudScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
CloudScroll.ScrollingDirection = Enum.ScrollingDirection.Y
CloudScroll.ScrollBarThickness = 2
CloudScroll.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
CloudScroll.Parent = CloudView

local CloudGridLayout = Instance.new("UIGridLayout")
CloudGridLayout.CellSize = UDim2.new(0.5, -4, 0, 184)
CloudGridLayout.CellPadding = UDim2.new(0, 8, 0, 8)
CloudGridLayout.SortOrder = Enum.SortOrder.LayoutOrder
CloudGridLayout.Parent = CloudScroll

local CloudStatusLabel = Instance.new("TextLabel")
CloudStatusLabel.Name = "CloudStatusLabel"
CloudStatusLabel.Size = UDim2.new(1, -16, 0, 24)
CloudStatusLabel.Position = UDim2.new(0, 8, 0, 6)
CloudStatusLabel.BackgroundTransparency = 1
CloudStatusLabel.Text = ""
CloudStatusLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
CloudStatusLabel.TextSize = 10
CloudStatusLabel.Font = Enum.Font.GothamMedium
CloudStatusLabel.TextXAlignment = Enum.TextXAlignment.Left
CloudStatusLabel.Visible = false
CloudStatusLabel.Parent = CloudScroll

local function resolveScriptBloxImageUrl(rawImage)
	if type(rawImage) ~= "string" or rawImage == "" then return "" end
	if rawImage:match("^https?://") then return rawImage end
	if rawImage:sub(1, 1) == "/" then return "https://scriptblox.com" .. rawImage end
	return "https://scriptblox.com/" .. rawImage
end

local function extractScriptTags(scriptItem)
	local tags = {}
	local seen = {}
	local function addTag(label)
		local cleaned = tostring(label or ""):gsub("^%s+", ""):gsub("%s+$", "")
		if cleaned == "" then return end
		local lower = cleaned:lower()
		if seen[lower] then return end
		seen[lower] = true
		table.insert(tags, cleaned)
	end
	if scriptItem.isUniversal == true or tostring(scriptItem.scriptType or ""):lower():find("universal", 1, true) then addTag("Universal") end
	if scriptItem.keySystem == false then addTag("Keyless")
	elseif scriptItem.keySystem == true then addTag("Key") end
	if scriptItem.isFree == true or tostring(scriptItem.price or ""):lower():find("free", 1, true) then addTag("Free") end
	if scriptItem.verified == true then addTag("Verified") end
	if scriptItem.patched == true then addTag("Patched") end
	if type(scriptItem.tags) == "table" then
		for _, t in ipairs(scriptItem.tags) do
			if type(t) == "string" then addTag(t)
			elseif type(t) == "table" and t.name then addTag(t.name) end
		end
	end
	if #tags == 0 then addTag("Free") end
	return tags
end

local cloudFetchToken = 0
local hasFetchedCloud = false

local function clearCloudCards()
	for _, child in ipairs(CloudScroll:GetChildren()) do
		if child:IsA("Frame") then child:Destroy() end
	end
end

local CodeBox
local updateEditorVisuals
local selectNavPage

local function fetchScriptBlox(queryText)
	cloudFetchToken += 1
	local myToken = cloudFetchToken
	clearCloudCards()
	CloudStatusLabel.Text = "Loading ScriptBlox..."
	CloudStatusLabel.Visible = true

	task.spawn(function()
		local cleanedQuery = tostring(queryText or ""):gsub("^%s+", ""):gsub("%s+$", "")
		local url = "https://scriptblox.com/api/script/fetch"
		if cleanedQuery ~= "" then
			url = "https://scriptblox.com/api/script/search?q=" .. HttpService:UrlEncode(cleanedQuery)
		end

		local ok, rawResponse = pcall(function() return game:HttpGet(url) end)

		if myToken ~= cloudFetchToken then return end
		if not ok or type(rawResponse) ~= "string" or rawResponse == "" then
			CloudStatusLabel.Text = "Failed to fetch ScriptBlox."
			return
		end

		local decodeOk, data = pcall(function() return HttpService:JSONDecode(rawResponse) end)
		if myToken ~= cloudFetchToken then return end

		local scriptsList = (decodeOk and type(data) == "table" and type(data.result) == "table" and type(data.result.scripts) == "table") and data.result.scripts or nil
		if not scriptsList or #scriptsList == 0 then
			CloudStatusLabel.Text = "No scripts found."
			return
		end

		CloudStatusLabel.Visible = false

		for idx, scriptItem in ipairs(scriptsList) do
			if myToken ~= cloudFetchToken then return end
			if idx > 20 then break end

			local title = tostring(scriptItem.title or "Untitled")
			local gameName = (type(scriptItem.game) == "table" and tostring(scriptItem.game.name or "")) or ""
			local scriptCode = tostring(scriptItem.script or "")
			local imgUrl = resolveScriptBloxImageUrl(scriptItem.image)
			local tags = extractScriptTags(scriptItem)

			local Card = Instance.new("Frame")
			Card.Name = "ScriptCard_" .. idx
			Card.LayoutOrder = idx
			Card.ClipsDescendants = true
			Card.BorderSizePixel = 0
			Card.Parent = CloudScroll
			applyWhiteLiquidGlass(Card, UDim.new(0, 10), 0.7, 135)

			local Thumb = Instance.new("ImageLabel")
			Thumb.Name = "Thumbnail"
			Thumb.Size = UDim2.new(1, -12, 0, 106)
			Thumb.Position = UDim2.new(0, 6, 0, 6)
			Thumb.BackgroundColor3 = Color3.fromRGB(25, 30, 42)
			Thumb.BackgroundTransparency = 0.45
			Thumb.BorderSizePixel = 0
			Thumb.Image = "rbxassetid://128721489639653"
			Thumb.ScaleType = Enum.ScaleType.Fit
			Thumb.Parent = Card

			local ThumbCorner = Instance.new("UICorner")
			ThumbCorner.CornerRadius = UDim.new(0, 8)
			ThumbCorner.Parent = Thumb

			local TagCornerBar = Instance.new("Frame")
			TagCornerBar.Name = "TagCornerBar"
			TagCornerBar.Size = UDim2.new(1, -8, 0, 14)
			TagCornerBar.Position = UDim2.new(0, 4, 0, 4)
			TagCornerBar.BackgroundTransparency = 1
			TagCornerBar.BorderSizePixel = 0
			TagCornerBar.ZIndex = 5
			TagCornerBar.Parent = Thumb

			local TagCornerLayout = Instance.new("UIListLayout")
			TagCornerLayout.FillDirection = Enum.FillDirection.Horizontal
			TagCornerLayout.SortOrder = Enum.SortOrder.LayoutOrder
			TagCornerLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
			TagCornerLayout.VerticalAlignment = Enum.VerticalAlignment.Center
			TagCornerLayout.Padding = UDim.new(0, 3)
			TagCornerLayout.Parent = TagCornerBar

			for tIdx, tagText in ipairs(tags) do
				if tIdx > 4 then break end
				local TagPill = Instance.new("Frame")
				TagPill.Name = "Tag_" .. tIdx
				TagPill.Size = UDim2.new(0, 0, 1, 0)
				TagPill.AutomaticSize = Enum.AutomaticSize.X
				TagPill.LayoutOrder = tIdx
				TagPill.BorderSizePixel = 0
				TagPill.ZIndex = 6
				TagPill.Parent = TagCornerBar
				applyWhiteLiquidGlass(TagPill, UDim.new(1, 0), 0.35, 135)

				local TagPad = Instance.new("UIPadding")
				TagPad.PaddingLeft = UDim.new(0, 5)
				TagPad.PaddingRight = UDim.new(0, 5)
				TagPad.Parent = TagPill

				local TagLbl = Instance.new("TextLabel")
				TagLbl.Size = UDim2.new(0, 0, 1, 0)
				TagLbl.AutomaticSize = Enum.AutomaticSize.X
				TagLbl.BackgroundTransparency = 1
				TagLbl.Text = tagText
				TagLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
				TagLbl.TextSize = 8
				TagLbl.Font = Enum.Font.GothamBold
				TagLbl.ZIndex = 7
				TagLbl.Parent = TagPill
			end

			if imgUrl ~= "" then
				task.spawn(function()
					local customAsset = loadImageFromUrl(imgUrl)
					if myToken == cloudFetchToken and customAsset ~= "" and Thumb and Thumb.Parent then
						Thumb.Image = customAsset
					end
				end)
			end

			local TitleLbl = Instance.new("TextLabel")
			TitleLbl.Name = "Title"
			TitleLbl.Size = UDim2.new(1, -12, 0, 24)
			TitleLbl.Position = UDim2.new(0, 6, 0, 116)
			TitleLbl.BackgroundTransparency = 1
			TitleLbl.Text = gameName ~= "" and (title .. " • " .. gameName) or title
			TitleLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
			TitleLbl.TextSize = 9
			TitleLbl.Font = Enum.Font.GothamBold
			TitleLbl.TextXAlignment = Enum.TextXAlignment.Left
			TitleLbl.TextYAlignment = Enum.TextYAlignment.Top
			TitleLbl.TextWrapped = true
			TitleLbl.TextTruncate = Enum.TextTruncate.AtEnd
			TitleLbl.Parent = Card

			local CopyToEditorBtn = Instance.new("TextButton")
			CopyToEditorBtn.Name = "CopyToEditorBtn"
			CopyToEditorBtn.Size = UDim2.new(0.5, -9, 0, 22)
			CopyToEditorBtn.Position = UDim2.new(0, 6, 1, -28)
			CopyToEditorBtn.Text = "Copy to Editor"
			CopyToEditorBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
			CopyToEditorBtn.TextSize = 9
			CopyToEditorBtn.Font = Enum.Font.GothamBold
			CopyToEditorBtn.TextTruncate = Enum.TextTruncate.AtEnd
			CopyToEditorBtn.BorderSizePixel = 0
			CopyToEditorBtn.Parent = Card
			applyWhiteLiquidGlass(CopyToEditorBtn, UDim.new(1, 0), 0.65, 135)

			local ExecBtn = Instance.new("TextButton")
			ExecBtn.Name = "ExecBtn"
			ExecBtn.Size = UDim2.new(0.5, -9, 0, 22)
			ExecBtn.Position = UDim2.new(0.5, 3, 1, -28)
			ExecBtn.Text = "Execute"
			ExecBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
			ExecBtn.TextSize = 9
			ExecBtn.Font = Enum.Font.GothamBold
			ExecBtn.BorderSizePixel = 0
			ExecBtn.Parent = Card
			applyWhiteLiquidGlass(ExecBtn, UDim.new(1, 0), 0.65, 135)

			CopyToEditorBtn.MouseButton1Click:Connect(function()
				if scriptCode ~= "" then
					CodeBox.Text = scriptCode
					if tabsData[currentTabIndex] then
						tabsData[currentTabIndex].Content = scriptCode
					end
					updateEditorVisuals()
					selectNavPage("Editor")
				else
					warn("No script source available for: " .. title)
				end
			end)

			ExecBtn.MouseButton1Click:Connect(function()
				if scriptCode ~= "" then
					local fn, err = loadstring(scriptCode)
					if fn then task.spawn(fn)
					else warn("ScriptBlox Execution Error: " .. tostring(err)) end
				else
					warn("No script source available for: " .. title)
				end
			end)
		end
	end)
end

CloudSearchBtn.MouseButton1Click:Connect(function()
	hasFetchedCloud = true
	fetchScriptBlox(CloudSearchBox.Text)
end)

CloudSearchBox.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		hasFetchedCloud = true
		fetchScriptBlox(CloudSearchBox.Text)
	end
end)

local SettingsView = Instance.new("Frame")
SettingsView.Name = "SettingsView"
SettingsView.Size = UDim2.new(1, 0, 1, 0)
SettingsView.Position = UDim2.new(0, 0, 0, 0)
SettingsView.BackgroundTransparency = 1
SettingsView.BorderSizePixel = 0
SettingsView.Visible = false
SettingsView.Parent = PageContainer
pageFrames["Settings"] = SettingsView

local SettingsSideBar = Instance.new("Frame")
SettingsSideBar.Name = "SettingsSideBar"
SettingsSideBar.Size = UDim2.new(0, 96, 1, 0)
SettingsSideBar.Position = UDim2.new(0, 0, 0, 0)
SettingsSideBar.BorderSizePixel = 0
SettingsSideBar.Parent = SettingsView
applyWhiteLiquidGlass(SettingsSideBar, UDim.new(0, 12), 0.72, 145)

local SettingsSideLayout = Instance.new("UIListLayout")
SettingsSideLayout.FillDirection = Enum.FillDirection.Vertical
SettingsSideLayout.SortOrder = Enum.SortOrder.LayoutOrder
SettingsSideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
SettingsSideLayout.VerticalAlignment = Enum.VerticalAlignment.Top
SettingsSideLayout.Padding = UDim.new(0, 6)
SettingsSideLayout.Parent = SettingsSideBar

local SettingsSidePad = Instance.new("UIPadding")
SettingsSidePad.PaddingTop = UDim.new(0, 8)
SettingsSidePad.PaddingBottom = UDim.new(0, 8)
SettingsSidePad.PaddingLeft = UDim.new(0, 6)
SettingsSidePad.PaddingRight = UDim.new(0, 6)
SettingsSidePad.Parent = SettingsSideBar

local SettingsContentPanel = Instance.new("Frame")
SettingsContentPanel.Name = "SettingsContentPanel"
SettingsContentPanel.Size = UDim2.new(1, -104, 1, 0)
SettingsContentPanel.Position = UDim2.new(0, 104, 0, 0)
SettingsContentPanel.ClipsDescendants = true
SettingsContentPanel.BorderSizePixel = 0
SettingsContentPanel.Parent = SettingsView
applyWhiteLiquidGlass(SettingsContentPanel, UDim.new(0, 12), 0.7, 145)

local settingsSubTabs = { "Video", "Ui", "Game" }
local settingsTabButtons = {}
local settingsTabFrames = {}
local activeSettingsTab = "Video"

local function createSettingScrollFrame(name)
	local sf = Instance.new("ScrollingFrame")
	sf.Name = name .. "Scroll"
	sf.Size = UDim2.new(1, -12, 1, -12)
	sf.Position = UDim2.new(0, 6, 0, 6)
	sf.BackgroundTransparency = 1
	sf.BorderSizePixel = 0
	sf.CanvasSize = UDim2.new(0, 0, 0, 0)
	sf.AutomaticCanvasSize = Enum.AutomaticSize.Y
	sf.ScrollingDirection = Enum.ScrollingDirection.Y
	sf.ScrollBarThickness = 2
	sf.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
	sf.Visible = false
	sf.Parent = SettingsContentPanel

	local layout = Instance.new("UIListLayout")
	layout.FillDirection = Enum.FillDirection.Vertical
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Padding = UDim.new(0, 6)
	layout.Parent = sf

	return sf
end

local function appendBetaFooter(parent, order)
	local betaLbl = Instance.new("TextLabel")
	betaLbl.Name = "BetaFooter"
	betaLbl.Size = UDim2.new(1, 0, 0, 18)
	betaLbl.LayoutOrder = order
	betaLbl.BackgroundTransparency = 1
	betaLbl.Text = "(all of these are in beta)"
	betaLbl.TextColor3 = Color3.fromRGB(215, 222, 238)
	betaLbl.TextSize = 9
	betaLbl.Font = Enum.Font.GothamMedium
	betaLbl.Parent = parent
end

local function createToggleRow(parent, order, labelText, initialVal, onChanged)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, 0, 0, 30)
	row.LayoutOrder = order
	row.BorderSizePixel = 0
	row.Parent = parent
	applyWhiteLiquidGlass(row, UDim.new(0, 8), 0.72, 135)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -56, 1, 0)
	lbl.Position = UDim2.new(0, 8, 0, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = labelText
	lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	lbl.TextSize = 10
	lbl.Font = Enum.Font.GothamMedium
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.TextTruncate = Enum.TextTruncate.AtEnd
	lbl.Parent = row

	local state = initialVal == true
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 42, 0, 20)
	btn.Position = UDim2.new(1, -48, 0.5, -10)
	btn.Text = state and "ON" or "OFF"
	btn.TextColor3 = state and Color3.fromRGB(20, 25, 35) or Color3.fromRGB(255, 255, 255)
	btn.TextSize = 9
	btn.Font = Enum.Font.GothamBold
	btn.BorderSizePixel = 0
	btn.Parent = row
	applyWhiteLiquidGlass(btn, UDim.new(1, 0), state and 0.15 or 0.72, 135)

	btn.MouseButton1Click:Connect(function()
		state = not state
		btn.Text = state and "ON" or "OFF"
		btn.TextColor3 = state and Color3.fromRGB(20, 25, 35) or Color3.fromRGB(255, 255, 255)
		btn.BackgroundTransparency = state and 0.15 or 0.72
		if onChanged then onChanged(state) end
	end)
end

local function createStepperRow(parent, order, labelText, initialVal, step, minVal, maxVal, onChanged)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, 0, 0, 30)
	row.LayoutOrder = order
	row.BorderSizePixel = 0
	row.Parent = parent
	applyWhiteLiquidGlass(row, UDim.new(0, 8), 0.72, 135)

	local current = tonumber(initialVal) or minVal

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -110, 1, 0)
	lbl.Position = UDim2.new(0, 8, 0, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = labelText
	lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	lbl.TextSize = 10
	lbl.Font = Enum.Font.GothamMedium
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.TextTruncate = Enum.TextTruncate.AtEnd
	lbl.Parent = row

	local minusBtn = Instance.new("TextButton")
	minusBtn.Size = UDim2.new(0, 22, 0, 20)
	minusBtn.Position = UDim2.new(1, -98, 0.5, -10)
	minusBtn.Text = "-"
	minusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	minusBtn.TextSize = 11
	minusBtn.Font = Enum.Font.GothamBold
	minusBtn.BorderSizePixel = 0
	minusBtn.Parent = row
	applyWhiteLiquidGlass(minusBtn, UDim.new(1, 0), 0.65, 135)

	local valLbl = Instance.new("TextLabel")
	valLbl.Size = UDim2.new(0, 44, 1, 0)
	valLbl.Position = UDim2.new(1, -74, 0, 0)
	valLbl.BackgroundTransparency = 1
	valLbl.Text = tostring(current)
	valLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	valLbl.TextSize = 10
	valLbl.Font = Enum.Font.GothamBold
	valLbl.Parent = row

	local plusBtn = Instance.new("TextButton")
	plusBtn.Size = UDim2.new(0, 22, 0, 20)
	plusBtn.Position = UDim2.new(1, -28, 0.5, -10)
	plusBtn.Text = "+"
	plusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	plusBtn.TextSize = 11
	plusBtn.Font = Enum.Font.GothamBold
	plusBtn.BorderSizePixel = 0
	plusBtn.Parent = row
	applyWhiteLiquidGlass(plusBtn, UDim.new(1, 0), 0.65, 135)

	local function applyStep(delta)
		local nextVal = math.clamp(current + delta, minVal, maxVal)
		nextVal = math.floor(nextVal * 100 + 0.5) / 100
		if nextVal == current then return end
		current = nextVal
		valLbl.Text = tostring(current)
		if onChanged then onChanged(current) end
	end

	minusBtn.MouseButton1Click:Connect(function() applyStep(-step) end)
	plusBtn.MouseButton1Click:Connect(function() applyStep(step) end)
end

local VideoTabFrame = createSettingScrollFrame("Video")
local UiTabFrame = createSettingScrollFrame("Ui")
local GameTabFrame = createSettingScrollFrame("Game")

settingsTabFrames["Video"] = VideoTabFrame
settingsTabFrames["Ui"] = UiTabFrame
settingsTabFrames["Game"] = GameTabFrame
VideoTabFrame.Visible = true

createStepperRow(VideoTabFrame, 1, "Blur Size", savedSettings.BlurSize, 2, 0, 56, function(val)
	savedSettings.BlurSize = val
	pcall(function()
		local blur = Lighting:FindFirstChild("SodiumBlur")
		if blur then blur.Size = val end
	end)
	saveSettingsState()
end)

createStepperRow(VideoTabFrame, 2, "FPS Cap", savedSettings.FPSCap, 15, 30, 240, function(val)
	savedSettings.FPSCap = val
	setFpsCap(val)
	saveSettingsState()
end)

createToggleRow(VideoTabFrame, 3, "Global Shadows", Lighting.GlobalShadows, function(state)
	pcall(function() Lighting.GlobalShadows = state end)
end)
appendBetaFooter(VideoTabFrame, 4)

createStepperRow(UiTabFrame, 1, "Glass Alpha", math.floor(savedSettings.GlassTransparency * 100), 5, 15, 90, function(pct)
	savedSettings.GlassTransparency = pct / 100
	refreshGlassTransparency()
	saveSettingsState()
end)

createStepperRow(UiTabFrame, 2, "Overlay Alpha", math.floor(savedSettings.OverlayTransparency * 100), 5, 0, 95, function(pct)
	savedSettings.OverlayTransparency = pct / 100
	DarkOverlay.BackgroundTransparency = savedSettings.OverlayTransparency
	saveSettingsState()
end)

local EditorBackgroundImage

createToggleRow(UiTabFrame, 3, "Editor Watermark", savedSettings.ShowBackgroundLogo, function(state)
	savedSettings.ShowBackgroundLogo = state
	if EditorBackgroundImage then EditorBackgroundImage.Visible = state end
	saveSettingsState()
end)
appendBetaFooter(UiTabFrame, 4)

local function applyCharacterStats()
	pcall(function()
		local char = LocalPlayer.Character
		if not char then return end
		local hum = char:FindFirstChildOfClass("Humanoid")
		if hum then
			hum.WalkSpeed = savedSettings.WalkSpeed
			hum.UseJumpPower = true
			hum.JumpPower = savedSettings.JumpPower
		end
	end)
end

createStepperRow(GameTabFrame, 1, "WalkSpeed", savedSettings.WalkSpeed, 4, 8, 120, function(val)
	savedSettings.WalkSpeed = val
	applyCharacterStats()
	saveSettingsState()
end)

createStepperRow(GameTabFrame, 2, "JumpPower", savedSettings.JumpPower, 10, 20, 200, function(val)
	savedSettings.JumpPower = val
	applyCharacterStats()
	saveSettingsState()
end)

createToggleRow(GameTabFrame, 3, "Auto Jump", savedSettings.AutoJump, function(state)
	savedSettings.AutoJump = state
	saveSettingsState()
end)
appendBetaFooter(GameTabFrame, 4)

RunService.Heartbeat:Connect(function()
	if savedSettings.AutoJump then
		pcall(function()
			local char = LocalPlayer.Character
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			if hum and hum.FloorMaterial ~= Enum.Material.Air then
				hum.Jump = true
			end
		end)
	end
end)

LocalPlayer.CharacterAdded:Connect(function()
	task.wait(0.2)
	applyCharacterStats()
end)

local function selectSettingsSubTab(tabName)
	activeSettingsTab = tabName
	for _, name in ipairs(settingsSubTabs) do
		local btn = settingsTabButtons[name]
		local frame = settingsTabFrames[name]
		local isSelected = (name == tabName)
		if btn then
			btn.BackgroundTransparency = isSelected and 0.18 or 0.72
			btn.TextColor3 = isSelected and Color3.fromRGB(20, 25, 35) or Color3.fromRGB(255, 255, 255)
		end
		if frame then frame.Visible = isSelected end
	end
end

for idx, subName in ipairs(settingsSubTabs) do
	local subBtn = Instance.new("TextButton")
	subBtn.Name = subName .. "SettingsTab"
	subBtn.Size = UDim2.new(1, 0, 0, 28)
	subBtn.LayoutOrder = idx
	subBtn.Text = subName
	subBtn.TextColor3 = (idx == 1) and Color3.fromRGB(20, 25, 35) or Color3.fromRGB(255, 255, 255)
	subBtn.TextSize = 10
	subBtn.Font = Enum.Font.GothamBold
	subBtn.BorderSizePixel = 0
	subBtn.Parent = SettingsSideBar
	applyWhiteLiquidGlass(subBtn, UDim.new(1, 0), (idx == 1) and 0.18 or 0.72, 135)
	settingsTabButtons[subName] = subBtn
	subBtn.MouseButton1Click:Connect(function() selectSettingsSubTab(subName) end)
end

local TabBarContainer = Instance.new("Frame")
TabBarContainer.Name = "TabBarContainer"
TabBarContainer.Size = UDim2.new(1, 0, 0, 30)
TabBarContainer.Position = UDim2.new(0, 0, 0, 0)
TabBarContainer.BackgroundTransparency = 1
TabBarContainer.BorderSizePixel = 0
TabBarContainer.ZIndex = 10
TabBarContainer.Parent = EditorView

local TabBar = Instance.new("ScrollingFrame")
TabBar.Name = "TabBar"
TabBar.Size = UDim2.new(1, -34, 1, 0)
TabBar.BorderSizePixel = 0
TabBar.CanvasSize = UDim2.new(0, 0, 0, 0)
TabBar.AutomaticCanvasSize = Enum.AutomaticSize.X
TabBar.ScrollingDirection = Enum.ScrollingDirection.X
TabBar.ScrollBarThickness = 0
TabBar.Parent = TabBarContainer
applyWhiteLiquidGlass(TabBar, UDim.new(1, 0), 0.72, 135)

local TabListLayout = Instance.new("UIListLayout")
TabListLayout.FillDirection = Enum.FillDirection.Horizontal
TabListLayout.SortOrder = Enum.SortOrder.LayoutOrder
TabListLayout.Padding = UDim.new(0, 5)
TabListLayout.Parent = TabBar

local TabPadding = Instance.new("UIPadding")
TabPadding.PaddingLeft = UDim.new(0, 6)
TabPadding.PaddingRight = UDim.new(0, 6)
TabPadding.PaddingTop = UDim.new(0, 4)
TabPadding.PaddingBottom = UDim.new(0, 4)
TabPadding.Parent = TabBar

local AddTabBtn = Instance.new("TextButton")
AddTabBtn.Name = "AddTabBtn"
AddTabBtn.Size = UDim2.new(0, 30, 1, 0)
AddTabBtn.Position = UDim2.new(1, -30, 0, 0)
AddTabBtn.Text = "+"
AddTabBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
AddTabBtn.TextSize = 14
AddTabBtn.Font = Enum.Font.GothamBold
AddTabBtn.BorderSizePixel = 0
AddTabBtn.Parent = TabBarContainer
applyWhiteLiquidGlass(AddTabBtn, UDim.new(1, 0), 0.68, 135)

local EditorPanel = Instance.new("Frame")
EditorPanel.Name = "EditorPanel"
EditorPanel.Size = UDim2.new(1, 0, 1, -72)
EditorPanel.Position = UDim2.new(0, 0, 0, 36)
EditorPanel.ClipsDescendants = true
EditorPanel.BorderSizePixel = 0
EditorPanel.Parent = EditorView
applyWhiteLiquidGlass(EditorPanel, UDim.new(0, 12), 0.7, 145)

EditorBackgroundImage = Instance.new("ImageLabel")
EditorBackgroundImage.Name = "EditorBackgroundImage"
EditorBackgroundImage.Size = UDim2.new(0, 110, 0, 110)
EditorBackgroundImage.AnchorPoint = Vector2.new(0.5, 0.5)
EditorBackgroundImage.Position = UDim2.new(0.5, 0, 0.5, 0)
EditorBackgroundImage.BackgroundTransparency = 1
EditorBackgroundImage.BorderSizePixel = 0
EditorBackgroundImage.Image = "rbxassetid://128721489639653"
EditorBackgroundImage.ImageColor3 = Color3.fromRGB(255, 255, 255)
EditorBackgroundImage.ImageTransparency = 0.76
EditorBackgroundImage.ScaleType = Enum.ScaleType.Fit
EditorBackgroundImage.Visible = savedSettings.ShowBackgroundLogo
EditorBackgroundImage.ZIndex = 1
EditorBackgroundImage.Parent = EditorPanel

local EditorScroll = Instance.new("ScrollingFrame")
EditorScroll.Name = "EditorScroll"
EditorScroll.Size = UDim2.new(1, -12, 1, -12)
EditorScroll.Position = UDim2.new(0, 6, 0, 6)
EditorScroll.BackgroundTransparency = 1
EditorScroll.BorderSizePixel = 0
EditorScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
EditorScroll.AutomaticCanvasSize = Enum.AutomaticSize.XY
EditorScroll.ScrollBarThickness = 2
EditorScroll.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
EditorScroll.ZIndex = 2
EditorScroll.Parent = EditorPanel

local LineNumbers = Instance.new("TextLabel")
LineNumbers.Name = "LineNumbers"
LineNumbers.Size = UDim2.new(0, 26, 1, 0)
LineNumbers.AutomaticSize = Enum.AutomaticSize.Y
LineNumbers.BackgroundTransparency = 1
LineNumbers.Text = "1"
LineNumbers.TextColor3 = Color3.fromRGB(200, 210, 230)
LineNumbers.TextTransparency = 0
LineNumbers.TextSize = 12
LineNumbers.Font = Enum.Font.Code
LineNumbers.TextXAlignment = Enum.TextXAlignment.Right
LineNumbers.TextYAlignment = Enum.TextYAlignment.Top
LineNumbers.ZIndex = 3
LineNumbers.Parent = EditorScroll

local HighlightLabel = Instance.new("TextLabel")
HighlightLabel.Name = "HighlightLabel"
HighlightLabel.Size = UDim2.new(1, -36, 1, 0)
HighlightLabel.Position = UDim2.new(0, 36, 0, 0)
HighlightLabel.AutomaticSize = Enum.AutomaticSize.Y
HighlightLabel.BackgroundTransparency = 1
HighlightLabel.Text = ""
HighlightLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
HighlightLabel.TextTransparency = 0
HighlightLabel.TextSize = 12
HighlightLabel.Font = Enum.Font.Code
HighlightLabel.TextXAlignment = Enum.TextXAlignment.Left
HighlightLabel.TextYAlignment = Enum.TextYAlignment.Top
HighlightLabel.RichText = true
HighlightLabel.ZIndex = 3
HighlightLabel.Parent = EditorScroll

if currentTabIndex > #tabsData then currentTabIndex = 1 end

CodeBox = Instance.new("TextBox")
CodeBox.Name = "CodeBox"
CodeBox.Size = UDim2.new(1, -36, 1, 0)
CodeBox.Position = UDim2.new(0, 36, 0, 0)
CodeBox.AutomaticSize = Enum.AutomaticSize.Y
CodeBox.BackgroundTransparency = 1
CodeBox.Text = tabsData[currentTabIndex].Content or ""
CodeBox.TextColor3 = Color3.fromRGB(255, 255, 255)
CodeBox.TextTransparency = 1
CodeBox.CursorPosition = 1
CodeBox.TextSize = 12
CodeBox.Font = Enum.Font.Code
CodeBox.TextXAlignment = Enum.TextXAlignment.Left
CodeBox.TextYAlignment = Enum.TextYAlignment.Top
CodeBox.ClearTextOnFocus = false
CodeBox.MultiLine = true
CodeBox.ZIndex = 4
CodeBox.Parent = EditorScroll

local function applySyntaxHighlighting(text)
	if #text > 25000 then
		local safeText = text:gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;")
		return '<font color="#FFFFFF">' .. safeText .. '</font>'
	end

	local tokens = {}
	local idx = 0

	local function saveToken(color, match)
		idx = idx + 1
		local token = "___TOKEN" .. idx .. "___"
		local safeMatch = match:gsub("%%", "%%%%")
		tokens[token] = '<font color="' .. color .. '">' .. safeMatch .. '</font>'
		return token
	end

	text = text:gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;")
	text = text:gsub("(%-%-[^\n]*)", function(m) return saveToken("#C8D2E6", m) end)
	text = text:gsub("(\"[^\"]*\")", function(m) return saveToken("#D8F8D8", m) end)
	text = text:gsub("('[^']*')", function(m) return saveToken("#D8F8D8", m) end)
	text = text:gsub("%f[%w%d%.](%d+%.?%d*)%f[%D]", function(m) return saveToken("#FFE4C4", m) end)

	local keywords = " and break do else elseif end false for function if in local nil not or repeat return then true until while "
	local globals = " print warn error game workspace script math string table task coroutine Instance "

	text = text:gsub("%f[%a](%w+)%f[%A]", function(w)
		if keywords:find(" " .. w .. " ", 1, true) then return saveToken("#EBD8FF", w)
		elseif globals:find(" " .. w .. " ", 1, true) then return saveToken("#FFF3C4", w) end
		return w
	end)

	for i = idx, 1, -1 do
		local token = "___TOKEN" .. i .. "___"
		text = text:gsub(token, tokens[token])
	end

	return text
end

updateEditorVisuals = function()
	local text = CodeBox.Text
	if tabsData[currentTabIndex] then tabsData[currentTabIndex].Content = text end

	local lineCount = 1
	for _ in string.gmatch(text, "\n") do lineCount = lineCount + 1 end

	local linesTable = {}
	for i = 1, lineCount do table.insert(linesTable, tostring(i)) end
	LineNumbers.Text = table.concat(linesTable, "\n")

	HighlightLabel.Text = applySyntaxHighlighting(text)
	HighlightLabel.TextTransparency = 0
	LineNumbers.TextTransparency = 0
	saveState()
end

local function smoothSwitchScriptTab(newIndex)
	currentTabIndex = newIndex
	CodeBox.Text = tabsData[currentTabIndex].Content or ""
	updateEditorVisuals()
	EditorScroll.CanvasPosition = Vector2.zero
	HighlightLabel.TextTransparency = 0.65
	LineNumbers.TextTransparency = 0.65
	TweenService:Create(HighlightLabel, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { TextTransparency = 0 }):Play()
	TweenService:Create(LineNumbers, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { TextTransparency = 0 }):Play()
end

local function restoreEditorSyntaxVisibility()
	updateEditorVisuals()
	HighlightLabel.TextTransparency = 0
	LineNumbers.TextTransparency = 0
end

local function getNavIndex(pageName)
	for idx, item in ipairs(navPages) do
		if item.Name == pageName then return idx end
	end
	return 1
end

local function updateHighlightPosition(pageName, instant)
	local idx = getNavIndex(pageName)
	local totalWidth = (#navPages * navSlotSize) + ((#navPages - 1) * navSlotGap)
	local rowStart = (pillWidth - totalWidth) / 2
	local centerX = rowStart + ((idx - 1) * (navSlotSize + navSlotGap)) + (navSlotSize / 2)
	local centerY = pillHeight / 2

	if highlightTween then highlightTween:Cancel() end

	local targetPos = UDim2.new(0, centerX, 0, centerY)
	if instant then
		ActiveCircleHighlight.Position = targetPos
	else
		highlightTween = TweenService:Create(ActiveCircleHighlight, TweenInfo.new(0.24, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Position = targetPos })
		highlightTween:Play()
	end
end

selectNavPage = function(pageName)
	if activePageName == pageName then return end
	local prevIndex = getNavIndex(activePageName)
	local nextIndex = getNavIndex(pageName)
	local dir = (nextIndex >= prevIndex) and 1 or -1

	activePageName = pageName
	pageSwitchToken += 1
	updateHighlightPosition(pageName, false)

	for name, btn in pairs(navButtons) do
		local iconImg = btn:FindFirstChild("Icon")
		if iconImg then
			TweenService:Create(iconImg, TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
				ImageColor3 = (name == pageName) and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(255, 255, 255)
			}):Play()
		end
	end

	for name, frame in pairs(pageFrames) do
		if name == pageName then
			if pageMoveTween then pageMoveTween:Cancel() end
			frame.Position = UDim2.new(0, dir * 18, 0, 0)
			frame.Visible = true
			pageMoveTween = TweenService:Create(frame, TweenInfo.new(0.2, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), { Position = UDim2.new(0, 0, 0, 0) })
			pageMoveTween:Play()
			if name == "Editor" then
				restoreEditorSyntaxVisibility()
			elseif name == "Cloud" and not hasFetchedCloud then
				hasFetchedCloud = true
				fetchScriptBlox(CloudSearchBox.Text)
			end
		else
			frame.Visible = false
			frame.Position = UDim2.new(0, 0, 0, 0)
		end
	end
end

for i, navData in ipairs(navPages) do
	local NavBtn = Instance.new("TextButton")
	NavBtn.Name = navData.Name .. "NavBtn"
	NavBtn.Size = UDim2.new(0, navSlotSize, 0, navSlotSize)
	NavBtn.BackgroundTransparency = 1
	NavBtn.Text = ""
	NavBtn.BorderSizePixel = 0
	NavBtn.LayoutOrder = i
	NavBtn.ZIndex = 53
	NavBtn.Parent = PillRow

	local NavIcon = Instance.new("ImageLabel")
	NavIcon.Name = "Icon"
	NavIcon.Size = UDim2.new(0, 16, 0, 16)
	NavIcon.AnchorPoint = Vector2.new(0.5, 0.5)
	NavIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
	NavIcon.BackgroundTransparency = 1
	NavIcon.Image = navData.Icon
	NavIcon.ImageColor3 = (i == 1) and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(255, 255, 255)
	NavIcon.ScaleType = Enum.ScaleType.Fit
	NavIcon.ZIndex = 54
	NavIcon.Parent = NavBtn

	navButtons[navData.Name] = NavBtn
	NavBtn.MouseButton1Click:Connect(function() selectNavPage(navData.Name) end)
end

updateHighlightPosition(activePageName, true)
CodeBox:GetPropertyChangedSignal("Text"):Connect(updateEditorVisuals)

local function updateTabBar()
	for _, child in ipairs(TabBar:GetChildren()) do
		if child:IsA("Frame") then child:Destroy() end
	end

	for i, tab in ipairs(tabsData) do
		tab.Name = ensureLuaExtension(tab.Name)
		local isActive = (i == currentTabIndex)
		local Tab = Instance.new("Frame")
		Tab.Size = UDim2.new(0, 108, 1, 0)
		Tab.BorderSizePixel = 0
		Tab.LayoutOrder = i
		Tab.Parent = TabBar
		applyWhiteLiquidGlass(Tab, UDim.new(1, 0), isActive and 0.45 or 0.78, 135)

		local TabButton = Instance.new("TextBox")
		TabButton.Size = UDim2.new(1, -20, 1, 0)
		TabButton.Position = UDim2.new(0, 8, 0, 0)
		TabButton.BackgroundTransparency = 1
		TabButton.BorderSizePixel = 0
		TabButton.Text = tab.Name
		TabButton.TextColor3 = isActive and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(215, 222, 238)
		TabButton.TextSize = 10
		TabButton.Font = Enum.Font.GothamMedium
		TabButton.TextXAlignment = Enum.TextXAlignment.Left
		TabButton.ClearTextOnFocus = false
		TabButton.MultiLine = false
		TabButton.TextEditable = false
		TabButton.ZIndex = 12
		TabButton.Parent = Tab

		local lastClickTime = 0

		local ClickDetector = Instance.new("TextButton")
		ClickDetector.Size = UDim2.new(1, -20, 1, 0)
		ClickDetector.BackgroundTransparency = 1
		ClickDetector.BorderSizePixel = 0
		ClickDetector.Text = ""
		ClickDetector.ZIndex = 14
		ClickDetector.Parent = Tab

		ClickDetector.MouseButton1Click:Connect(function()
			local currentTime = tick()
			local isDoubleTap = (currentTime - lastClickTime) < 0.4
			lastClickTime = currentTime

			if currentTabIndex ~= i then
				smoothSwitchScriptTab(i)
				updateTabBar()
			end

			if isDoubleTap then
				ClickDetector.Visible = false
				TabButton.TextEditable = true
				TabButton.Text = TabButton.Text:gsub("%.lua$", "")
				TabButton:CaptureFocus()
			end
		end)

		TabButton.FocusLost:Connect(function()
			TabButton.TextEditable = false
			ClickDetector.Visible = true
			local finalName = ensureLuaExtension(TabButton.Text)
			tabsData[i].Name = finalName
			TabButton.Text = finalName
			saveState()
		end)

		local CloseBtn = Instance.new("ImageButton")
		CloseBtn.Size = UDim2.new(0, 10, 0, 10)
		CloseBtn.Position = UDim2.new(1, -14, 0.5, -5)
		CloseBtn.BackgroundTransparency = 1
		CloseBtn.BorderSizePixel = 0
		CloseBtn.Image = "rbxassetid://8530043932"
		CloseBtn.ImageColor3 = Color3.fromRGB(255, 255, 255)
		CloseBtn.ZIndex = 15
		CloseBtn.Parent = Tab

		CloseBtn.MouseButton1Click:Connect(function()
			if #tabsData > 1 then
				table.remove(tabsData, i)
				local targetIdx = currentTabIndex
				if targetIdx > #tabsData then targetIdx = #tabsData end
				smoothSwitchScriptTab(targetIdx)
				updateTabBar()
				saveState()
			else
				tabsData[1].Content = NEW_TAB_TEMPLATE
				tabsData[1].Name = "script.lua"
				smoothSwitchScriptTab(1)
				updateTabBar()
				saveState()
			end
		end)
	end
	saveState()
end

AddTabBtn.MouseButton1Click:Connect(function()
	local newName = ensureLuaExtension("script" .. (#tabsData + 1))
	table.insert(tabsData, { Name = newName, Content = NEW_TAB_TEMPLATE })
	smoothSwitchScriptTab(#tabsData)
	updateTabBar()
end)

updateTabBar()
updateEditorVisuals()

local ActionBar = Instance.new("Frame")
ActionBar.Name = "ActionBar"
ActionBar.Size = UDim2.new(1, 0, 0, 28)
ActionBar.Position = UDim2.new(0, 0, 1, -28)
ActionBar.BackgroundTransparency = 1
ActionBar.BorderSizePixel = 0
ActionBar.Parent = EditorView

local ActionLayout = Instance.new("UIListLayout")
ActionLayout.FillDirection = Enum.FillDirection.Horizontal
ActionLayout.SortOrder = Enum.SortOrder.LayoutOrder
ActionLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
ActionLayout.VerticalAlignment = Enum.VerticalAlignment.Center
ActionLayout.Padding = UDim.new(0, 6)
ActionLayout.Parent = ActionBar

local actionButtons = {
	{ Name = "Execute",    Icon = "rbxassetid://8215093320",       Tip = "Executes the code." },
	{ Name = "Clear",      Icon = "rbxassetid://11768918600",      Tip = "Clears the code." },
	{ Name = "Execute CB", Icon = "rbxassetid://103287906385313",  Tip = "Executes the last thing in your clipboard." },
	{ Name = "Paste CB",   Icon = "rbxassetid://91403080584860",   Tip = "Pastes the last thing from your clipboard." },
}

for i, btnData in ipairs(actionButtons) do
	local Btn = Instance.new("TextButton")
	Btn.Size = UDim2.new(0.25, -5, 1, 0)
	Btn.Text = ""
	Btn.BorderSizePixel = 0
	Btn.LayoutOrder = i
	Btn.Parent = ActionBar
	applyWhiteLiquidGlass(Btn, UDim.new(1, 0), 0.68, 135)

	local Icon = Instance.new("ImageLabel")
	Icon.Name = "Icon"
	Icon.Size = UDim2.new(0, 12, 0, 12)
	Icon.AnchorPoint = Vector2.new(0, 0.5)
	Icon.Position = UDim2.new(0, 9, 0.5, 0)
	Icon.BackgroundTransparency = 1
	Icon.Image = btnData.Icon
	Icon.ImageColor3 = Color3.fromRGB(255, 255, 255)
	Icon.Parent = Btn

	local TextLbl = Instance.new("TextLabel")
	TextLbl.Name = "TextLbl"
	TextLbl.Size = UDim2.new(1, -24, 1, 0)
	TextLbl.Position = UDim2.new(0, 24, 0, 0)
	TextLbl.BackgroundTransparency = 1
	TextLbl.Text = btnData.Name
	TextLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	TextLbl.TextSize = 10
	TextLbl.Font = Enum.Font.GothamBold
	TextLbl.TextXAlignment = Enum.TextXAlignment.Left
	TextLbl.TextTruncate = Enum.TextTruncate.AtEnd
	TextLbl.Parent = Btn

	Btn.MouseButton1Click:Connect(function()
		local codeToRun = CodeBox.Text
		if btnData.Name == "Execute" then
			local func, err = loadstring(codeToRun)
			if func then task.spawn(func) else warn("Execution Error: " .. tostring(err)) end
		elseif btnData.Name == "Clear" then
			CodeBox.Text = ""
			if tabsData[currentTabIndex] then tabsData[currentTabIndex].Content = "" end
			updateEditorVisuals()
		elseif btnData.Name == "Execute CB" then
			local clipContent = getClipboardContent()
			if clipContent ~= "" then
				local func, err = loadstring(clipContent)
				if func then task.spawn(func)
				else warn("Execute CB Error: " .. tostring(err)) end
			else
				warn("Execute CB Error: Clipboard is empty or unsupported.")
			end
		elseif btnData.Name == "Paste CB" then
			local clipContent = getClipboardContent()
			if clipContent ~= "" then
				CodeBox.Text = clipContent
				tabsData[currentTabIndex].Content = clipContent
				updateEditorVisuals()
			else
				warn("Paste CB Error: Clipboard is empty or unsupported.")
			end
		end
	end)

	Btn.MouseButton1Down:Connect(function() showBubble(Btn, btnData.Tip) end)
	Btn.MouseButton1Up:Connect(hideBubble)
	Btn.MouseLeave:Connect(hideBubble)
end

task.spawn(function()
	task.wait(0.05)
	TweenService:Create(DarkOverlay, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		BackgroundTransparency = savedSettings.OverlayTransparency
	}):Play()
	TweenService:Create(MainContainer, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
		Position = UDim2.new(0.5, 0, 0.5, 0)
	}):Play()
end)
