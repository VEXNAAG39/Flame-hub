local Library = (function()
if getgenv().VexHub then 
	if game.CoreGui:FindFirstChild("VexHub GUI") then
		for i, v in ipairs(game.CoreGui:GetChildren()) do
			if string.find(v.Name,  "VexHub") then
				v:Destroy()
			end
		end
	end
end
getgenv().VexHub = true

local DisableAnimation = game.Players.LocalPlayer.PlayerGui:FindFirstChild('TouchGui')
local T1UIColor = {
	["Border Color"] = Color3.fromRGB(255, 43, 43),
	["Click Effect Color"] = Color3.fromRGB(230, 230, 230),
	["Setting Icon Color"] = Color3.fromRGB(230, 230, 230),
	["Logo Image"] = "rbxassetid://5009915795",
	["Search Icon Color"] = Color3.fromRGB(240, 240, 230),
	["Search Icon Highlight Color"] = Color3.fromRGB(255, 43, 43),
	["GUI Text Color"] = Color3.fromRGB(235, 235, 230),
	["Text Color"] = Color3.fromRGB(235, 235, 230),
	["Placeholder Text Color"] = Color3.fromRGB(170, 170, 160),
	["Title Text Color"] = Color3.fromRGB(255, 43, 43),
	["Background Main Color"] = Color3.fromRGB(18, 18, 22),
	["Background 1 Color"] = Color3.fromRGB(28, 28, 34),
	["Background 1 Transparency"] = 0.1,
	["Background 2 Color"] = Color3.fromRGB(38, 38, 46),
	["Background 3 Color"] = Color3.fromRGB(48, 48, 56),
	["Background Image"] = "",
	["Page Selected Color"] = Color3.fromRGB(255, 43, 43),
	["Section Text Color"] = Color3.fromRGB(220, 220, 210),
	["Section Underline Color"] = Color3.fromRGB(255, 43, 43),
	["Toggle Border Color"] = Color3.fromRGB(255, 43, 43),
	["Toggle Checked Color"] = Color3.fromRGB(255, 43, 43),
	["Toggle Desc Color"] = Color3.fromRGB(185, 185, 185),
	["Button Color"] = Color3.fromRGB(255, 43, 43),
	["Label Color"] = Color3.fromRGB(38, 38, 42),
	["Dropdown Icon Color"] = Color3.fromRGB(230, 230, 230),
	["Dropdown Selected Color"] = Color3.fromRGB(255, 43, 43),
	["Dropdown Selected Check Color"] = Color3.fromRGB(191, 27, 27),
	["Textbox Highlight Color"] = Color3.fromRGB(255, 43, 43),
	["Box Highlight Color"] = Color3.fromRGB(255, 43, 43),
	["Slider Line Color"] = Color3.fromRGB(255, 43, 43),
	["Slider Highlight Color"] = Color3.fromRGB(143, 19, 19),
	["Tween Animation 1 Speed"] = DisableAnimation and 0 or 0.25,
	["Tween Animation 2 Speed"] = DisableAnimation and 0 or 0.5,
	["Tween Animation 3 Speed"] = DisableAnimation and 0 or 0.1,
	["Text Stroke Transparency"] = 0.5
}

getgenv().UIColor = T1UIColor
getgenv().AllControls = {}
getgenv().UIToggled = false


local currcolor = {}
local Library = {};
local Library_Function = {}
local TweenService = game:GetService('TweenService')
local uis = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local function makeDraggable(topBarObject, object)
	local dragging = nil
	local dragInput = nil
	local dragStart = nil
	local startPosition = nil
	topBarObject.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPosition = object.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)
	topBarObject.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)
	uis.InputChanged:Connect(function(input)
		if input == dragInput and dragging then
			local delta = input.Position - dragStart
			if not djtmemay and cac then
				TweenService:Create(object, TweenInfo.new(DisableAnimation and 0 or 0.35, Enum.EasingStyle.Linear, Enum.EasingDirection.Out), {
					Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
				}):Play()
			elseif not djtmemay and not cac then
				object.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
			end
		end
	end)
end

Library_Function.Gui = Instance.new('ScreenGui')
Library_Function.Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.Gui.Name = 'VexHub GUI'
Library_Function.Gui.Enabled = false

getgenv().ReadyForGuiLoaded = false
spawn(function()
	repeat
		task.wait()
	until getgenv().ReadyForGuiLoaded
	if getgenv().UIToggled then
		Library_Function.Gui.Enabled = true
	end
end)


Library_Function.NotiGui = Instance.new('ScreenGui')
Library_Function.NotiGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.NotiGui.Name = 'VexHub Notification'

Library_Function.HideGui = Instance.new('ScreenGui')
Library_Function.HideGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.HideGui.Name = 'VexHub Toggle'


local btnHide = Instance.new('TextButton', Library_Function.HideGui) 
btnHide.BackgroundTransparency = 1
btnHide.Text = ""
btnHide.AnchorPoint = Vector2.new(0, 1)
btnHide.Size = UDim2.new(0, 50, 0, 50)
btnHide.Position = UDim2.new(0, 15, 1, -15)

local btnHideFrame = Instance.new('Frame', btnHide)
btnHideFrame.AnchorPoint = Vector2.new(0, 1)
btnHideFrame.Size = UDim2.new(0, 50, 0, 50)
btnHideFrame.Position = UDim2.new(0, 0, 1, 0)
btnHideFrame.Name = "dut dit"
btnHideFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
btnHideFrame.BackgroundTransparency = getgenv().UIToggled and 0 or .25

local imgHide = Instance.new('ImageLabel', btnHide)
imgHide.AnchorPoint = Vector2.new(0, 0)
imgHide.Image = getgenv().UIColor["Logo Image"]
imgHide.BackgroundTransparency = 1
imgHide.Size = UDim2.new(0, getgenv().UIToggled and (getgenv().T1 and 30 or 40) or (getgenv().T1 and 25 or 30), 0, getgenv().UIToggled and (getgenv().T1 and 30 or 40) or (getgenv().T1 and 25 or 30))
imgHide.AnchorPoint = Vector2.new(.5, .5)
imgHide.Position = UDim2.new(.5, 0, .5, 0)

local UICornerBtnHide = Instance.new("UICorner")
UICornerBtnHide.Parent = btnHideFrame
UICornerBtnHide.CornerRadius = UDim.new(1, 0)

Library.ToggleUI = function()
	getgenv().UIToggled = not getgenv().UIToggled
	local sizeXY = getgenv().UIToggled and (getgenv().T1 and 30 or 40) or (getgenv().T1 and 25 or 30)
	TweenService:Create(imgHide, TweenInfo.new(DisableAnimation and 0 or .25), {
		Size = UDim2.new(0, sizeXY, 0, sizeXY)
	}):Play()
	TweenService:Create(btnHideFrame, TweenInfo.new(DisableAnimation and 0 or .25), {
		BackgroundTransparency = getgenv().UIToggled and 0 or .25
	}):Play()
	if game.CoreGui:FindFirstChild("VexHub GUI") then
		for a, b in ipairs(game.CoreGui:GetChildren()) do
			if b.Name == "VexHub GUI" then
				b.Enabled = getgenv().UIToggled
			end
		end
	end
end

Library.DestroyUI = function()
	if game.CoreGui:FindFirstChild("VexHub GUI") then
		for i, v in ipairs(game.CoreGui:GetChildren()) do
			if string.find(v.Name,  "VexHub") then
				v:Destroy()
			end
		end
	end
end

if true then
	local button = btnHide -- Assuming this is a TextButton or ImageButton
	local UIS = game:GetService("UserInputService")
	
	local dragging = false
	local dragInput, dragStart, startPos
	local holdTime = 0.1 -- Time to hold before dragging is enabled
	local holdStarted = 0
	
	-- Function to update the button's position
	local function update(input)
		local delta = input.Position - dragStart
		button.Position = UDim2.new(
			startPos.X.Scale, startPos.X.Offset + delta.X,
			startPos.Y.Scale, startPos.Y.Offset + delta.Y
		)
	end
	
	-- Function to detect the start of dragging (for both mouse and touch)
	local function onInputBegan(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			holdStarted = tick() -- Record the time when holding starts
			dragStart = input.Position
			startPos = button.Position
	
			-- Listen for release to stop dragging
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					holdStarted = 0 -- Reset the hold timer
				end
			end)
		end
	end
	
	-- Function to detect when dragging stops
	local function onInputEnded(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
			holdStarted = 0 -- Reset the hold timer
		end
	end
	
	-- Detect input movement (for both mouse and touch)
	local function onInputChanged(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end
	
	-- Connect the events
	button.InputBegan:Connect(onInputBegan)
	button.InputEnded:Connect(onInputEnded)
	button.InputChanged:Connect(onInputChanged)
	
	-- RenderStepped updates the position while dragging
	RunService.RenderStepped:Connect(function()
		if holdStarted > 0 and (tick() - holdStarted >= holdTime) and not dragging then
			dragging = true
		end
	
		if dragging and dragInput then
			update(dragInput)
		end
	end)
		
end

btnHide.MouseButton1Click:Connect(function() 
	Library.ToggleUI()
end)

local NotiContainer = Instance.new("Frame")
local NotiList = Instance.new("UIListLayout")

NotiContainer.Name = "NotiContainer"
NotiContainer.Parent = Library_Function.NotiGui
NotiContainer.AnchorPoint = Vector2.new(1, 1)
NotiContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
NotiContainer.BackgroundTransparency = 1.000
NotiContainer.Position = UDim2.new(1, -5, 1, -5)
NotiContainer.Size = UDim2.new(0, 350, 1, -10)

NotiList.Name = "NotiList"
NotiList.Parent = NotiContainer
NotiList.SortOrder = Enum.SortOrder.LayoutOrder
NotiList.VerticalAlignment = Enum.VerticalAlignment.Bottom
NotiList.Padding = UDim.new(0, 5)


Library_Function.Gui.Parent = game:GetService('CoreGui')
Library_Function.NotiGui.Parent = game:GetService('CoreGui')
Library_Function.HideGui.Parent = game:GetService('CoreGui')

function Library_Function.Getcolor(color)
	return {
		math.floor(color.r * 255),
		math.floor(color.g * 255),
		math.floor(color.b * 255)
	}
end

local libCreateNoti = function(Setting)
	getgenv().TitleNameNoti = Setting.Title or ""; 
	local Description = Setting.Description or Setting.Desc or Setting.Content or ""; 
	local Duration = Setting.Duration or Setting.Timeshow or Setting.Delay or 10;

	local NotiFrame = Instance.new("Frame")
	local Noticontainer = Instance.new("Frame")
	local UICorner = Instance.new("UICorner")
	local Topnoti = Instance.new("Frame")
	local Ruafimg = Instance.new("ImageLabel")
	local RuafimgCorner = Instance.new("UICorner")
	local TextLabelNoti = Instance.new("TextLabel")
	local CloseContainer = Instance.new("Frame")
	local CloseImage = Instance.new("ImageLabel")
	local TextButton = Instance.new("TextButton")
	local TextLabelNoti2 = Instance.new("TextLabel")

	NotiFrame.Name = "NotiFrame"
	NotiFrame.Parent = NotiContainer
	NotiFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	NotiFrame.BackgroundTransparency = 1.000
	NotiFrame.ClipsDescendants = true
	NotiFrame.Position = UDim2.new(0, 0, 0, 0)
	NotiFrame.Size = UDim2.new(1, 0, 0, 0)
	NotiFrame.AutomaticSize = Enum.AutomaticSize.Y

	Noticontainer.Name = "Noticontainer"
	Noticontainer.Parent = NotiFrame
	Noticontainer.Position = UDim2.new(1, 0, 0, 0)
	Noticontainer.Size = UDim2.new(1, 0, 1, 6)
	Noticontainer.AutomaticSize = Enum.AutomaticSize.Y
	Noticontainer.BackgroundColor3 = getgenv().UIColor["Background 3 Color"]
	UICorner.CornerRadius = UDim.new(0, 4)
	UICorner.Parent = Noticontainer

	Topnoti.Name = "Topnoti"
	Topnoti.Parent = Noticontainer
	Topnoti.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	Topnoti.BackgroundTransparency = 1.000
	Topnoti.Position = UDim2.new(0, 0, 0, 5)
	Topnoti.Size = UDim2.new(1, 0, 0, 25)

	Ruafimg.Name = "Ruafimg"
	Ruafimg.Parent = Topnoti
	Ruafimg.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	Ruafimg.BackgroundTransparency = 1.000
	Ruafimg.Position = UDim2.new(0, 5, 0, getgenv().T1 and 5 or 0)
	Ruafimg.Size = UDim2.new(0, getgenv().T1 and 30 or 25, 0, getgenv().T1 and 15 or 25)
	Ruafimg.Image = getgenv().UIColor["Logo Image"]

	RuafimgCorner.CornerRadius = UDim.new(1, 0)
	RuafimgCorner.Name = "RuafimgCorner"
	RuafimgCorner.Parent = Ruafimg
	
	local colorR = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[1])
	local colorG = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[2])
	local colorB = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[3])
	local color = colorR .. ',' .. colorG .. ',' .. colorB
    TextLabelNoti.Text = "<font color=\"rgb(" .. tostring(color or "255,43,43") .. ")\">" .. tostring("VexHub") .. "</font> " .. tostring(getgenv().TitleNameNoti or "")
    
	TextLabelNoti.Name = "TextLabelNoti"
	TextLabelNoti.Parent = Topnoti
	TextLabelNoti.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextLabelNoti.BackgroundTransparency = 1.000
	TextLabelNoti.Position = UDim2.new(0, getgenv().T1 and 40 or 35, 0, 0)
	TextLabelNoti.Size = UDim2.new(1, getgenv().T1 and -40 or -35, 1, 0)
	TextLabelNoti.Font = Enum.Font.GothamBold
	TextLabelNoti.TextSize = 14.000
	TextLabelNoti.TextWrapped = true
	TextLabelNoti.TextXAlignment = Enum.TextXAlignment.Left
	TextLabelNoti.RichText = true
	TextLabelNoti.TextColor3 = getgenv().UIColor["GUI Text Color"]

	CloseContainer.Name = "CloseContainer"
	CloseContainer.Parent = Topnoti
	CloseContainer.AnchorPoint = Vector2.new(1, 0.5)
	CloseContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	CloseContainer.BackgroundTransparency = 1.000
	CloseContainer.Position = UDim2.new(1, -4, 0.5, 0)
	CloseContainer.Size = UDim2.new(0, 22, 0, 22)

	CloseImage.Name = "CloseImage"
	CloseImage.Parent = CloseContainer
	CloseImage.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	CloseImage.BackgroundTransparency = 1.000
	CloseImage.Size = UDim2.new(1, 0, 1, 0)
	CloseImage.Image = "rbxassetid://3926305904"
	CloseImage.ImageRectOffset = Vector2.new(284, 4)
	CloseImage.ImageRectSize = Vector2.new(24, 24)
	CloseImage.ImageColor3 = getgenv().UIColor["Search Icon Color"]

	TextButton.Parent = CloseContainer
	TextButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextButton.BackgroundTransparency = 1.000
	TextButton.Size = UDim2.new(1, 0, 1, 0)
	TextButton.Font = Enum.Font.SourceSans
	TextButton.Text = ""
	TextButton.TextColor3 = Color3.fromRGB(0, 0, 0)
	TextButton.TextSize = 14.000

	if Description then
		TextLabelNoti2.Name = 'TextColor'
		TextLabelNoti2.Parent = Noticontainer
		TextLabelNoti2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TextLabelNoti2.BackgroundTransparency = 1.000
		TextLabelNoti2.Position = UDim2.new(0, 10, 0, 35)
		TextLabelNoti2.Size = UDim2.new(1, -15, 0, 0)
		TextLabelNoti2.Font = Enum.Font.GothamBold
		TextLabelNoti2.Text = Description
		TextLabelNoti2.TextSize = 14.000
		TextLabelNoti2.TextXAlignment = Enum.TextXAlignment.Left
		TextLabelNoti2.RichText = true
		TextLabelNoti2.TextColor3 = getgenv().UIColor["Text Color"]
		TextLabelNoti2.AutomaticSize = Enum.AutomaticSize.Y
		TextLabelNoti2.TextWrapped = true
	end

	local function remove()
		TweenService:Create(Noticontainer, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
			Position = UDim2.new(1, 0, 0, 0)
		}):Play()
		wait(.25)
		NotiFrame:Destroy()
	end

	TweenService:Create(Noticontainer, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
		Position = UDim2.new(0, 0, 0, 0)
	}):Play()

	TextButton.MouseEnter:Connect(function()
		TweenService:Create(CloseImage, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
			ImageColor3 = getgenv().UIColor["Search Icon Highlight Color"]
		}):Play()
	end)

	TextButton.MouseLeave:Connect(function()
		TweenService:Create(CloseImage, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
			ImageColor3 = getgenv().UIColor["Search Icon Color"]
		}):Play()
	end)

	TextButton.MouseButton1Click:Connect(function()
		wait(.25)
		remove()
	end)

	spawn(function()
		wait(Duration)
		remove()
	end)

end

function Library:Notify(Setting, bypass)
	if not getgenv().Config or bypass then
		local s, e = pcall(function()
			libCreateNoti(Setting)
		end)
		if e then
			print(e)
		end
	end
end

function Library:CreateWindow(Setting)
    local TitleNameMain = Setting.Title or "VexHub"
    getgenv().MainDesc = Setting.Desc or Setting.Subtitle or ""
    
    if Setting.Image then
        getgenv().UIColor["Logo Image"] = Setting.Image
    end
    
	local djtmemay = false
	cac = false

	local Main = Instance.new("Frame")
	local maingui = Instance.new("ImageLabel")
	local MainCorner = Instance.new("UICorner")
	local TopMain = Instance.new("Frame")
	local Ruafimg = Instance.new("ImageLabel")
	local TextLabelMain = Instance.new("TextLabel")
	local PageControl = Instance.new("Frame")
	local UICorner = Instance.new("UICorner")
	local ControlList = Instance.new("ScrollingFrame")
	local UIListLayout = Instance.new("UIListLayout")
	local ControlTitle = Instance.new("TextLabel")
	local MainPage = Instance.new("Frame")
	local UIPage = Instance.new("UIPageLayout")
	local Concacontainer = Instance.new("Frame")
	local Concacmain = Instance.new("Frame")
	local MainContainer

	Main.Name = "Main"
	Main.Parent = Library_Function.Gui
	Main.BackgroundColor3 = Color3.fromRGB(42, 42, 42)
	Main.BackgroundTransparency = 1.000
	Main.Position = UDim2.new(0.5, 0, 0.5, 0)
	Main.AnchorPoint = Vector2.new(0.5, 0.5)
	Main.Size = UDim2.new(0, 629, 0, 359)

	makeDraggable(Main, Main)

	maingui.Name = "maingui"
	maingui.Parent = Main
	maingui.AnchorPoint = Vector2.new(0.5, 0.5)
	maingui.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	maingui.BackgroundTransparency = 1.000
	maingui.Position = UDim2.new(0.5, 0, 0.5, 0)
	maingui.Selectable = true
	maingui.Size = UDim2.new(1, 30, 1, 30)
	maingui.Image = "rbxassetid://8068653048"
	maingui.ScaleType = Enum.ScaleType.Slice
	maingui.SliceCenter = Rect.new(15, 15, 175, 175)
	maingui.SliceScale = 1.300
	maingui.ImageColor3 = getgenv().UIColor["Border Color"]
	maingui.ImageTransparency = 1

	maingui.ImageColor3 = getgenv().UIColor['Title Text Color']

	MainContainer = Instance.new("ImageLabel")
	MainContainer.Name = "MainContainer"
	MainContainer.Parent = Main
	MainContainer.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
	MainContainer.Size = UDim2.new(1, 0, 1, 0)

	local uistr = Instance.new("UIStroke", MainContainer);
	uistr.Thickness = 1;
	uistr.Color = Color3.fromRGB(90, 90, 70);

	local uigradient = Instance.new("UIGradient", MainContainer);
	uigradient.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(200, 200, 200))
	}
	uigradient.Rotation = 90
	uigradient.Transparency = NumberSequence.new{
		NumberSequenceKeypoint.new(0, 0.92),
		NumberSequenceKeypoint.new(1, 0.92)
	}

	getgenv().ReadyForGuiLoaded = true
	
	MainCorner.CornerRadius = UDim.new(0, 5)
	MainCorner.Name = "MainCorner"
	MainCorner.Parent = MainContainer

	Concacontainer.Name = "Concacontainer"
	Concacontainer.Parent = MainContainer
	Concacontainer.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Concacontainer.BackgroundTransparency = 1.000
	Concacontainer.ClipsDescendants = true
	Concacontainer.Position = UDim2.new(0, 0, 0, 30)
	Concacontainer.Size = UDim2.new(1, 0, 1, -30)
	
	Concacmain.Name = "Concacmain"
	Concacmain.Parent = Concacontainer
	Concacmain.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Concacmain.BackgroundTransparency = 1.000
	Concacmain.Selectable = true
	Concacmain.Size = UDim2.new(1, 0, 1, 0)
	
	TopMain.Name = "TopMain"
	TopMain.Parent = MainContainer
	TopMain.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	TopMain.BackgroundTransparency = 1.000
	TopMain.Size = UDim2.new(1, 0, 0, 25)
	
	local TopStroke = Instance.new("Frame", TopMain)
	TopStroke.Name = "TopStroke"
	TopStroke.BackgroundColor3 = Color3.fromRGB(90, 90, 70)
	TopStroke.BackgroundTransparency = 0.6
	TopStroke.BorderSizePixel = 0
	TopStroke.Position = UDim2.new(0, 0, 1, -1)
	TopStroke.Size = UDim2.new(1, 0, 0, 1)
	
	Ruafimg.Name = "Ruafimg"
	Ruafimg.Parent = TopMain
	Ruafimg.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Ruafimg.BackgroundTransparency = 1.000
	Ruafimg.Position = UDim2.new(0, 5, 0, 0)
	Ruafimg.Size = UDim2.new(0, 25, 0, 25)
	Ruafimg.Image = getgenv().UIColor["Logo Image"]

	TextLabelMain.Name = "TextLabelMain"
	TextLabelMain.Parent = TopMain
	TextLabelMain.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextLabelMain.BackgroundTransparency = 1.000
	TextLabelMain.Position = UDim2.new(0, 220, 0, 0)
	TextLabelMain.Size = UDim2.new(1, -35, 1, 0)
	TextLabelMain.Font = Enum.Font.GothamBold
	TextLabelMain.RichText = true
	TextLabelMain.TextSize = 16.000
	TextLabelMain.TextWrapped = true
	TextLabelMain.TextXAlignment = Enum.TextXAlignment.Left
	TextLabelMain.TextColor3 = getgenv().UIColor["GUI Text Color"]

	local colorR = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[1])
	local colorG = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[2])
	local colorB = tostring(Library_Function.Getcolor(getgenv().UIColor['Title Text Color'])[3])
	local color = colorR .. ',' .. colorG .. ',' .. colorB
    TextLabelMain.Text = "<font color=\"rgb(" .. tostring(color or "255,43,43") .. ")\">" .. tostring(TitleNameMain or "VexHub") .. "</font> " .. tostring(getgenv().MainDesc or "")

	PageControl.Name = "Background1"
	PageControl.Parent = Concacmain
	PageControl.Position = UDim2.new(0, 5, 0, 0)
	PageControl.Size = UDim2.new(0, 180, 0, 325)
	PageControl.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
	PageControl.BackgroundTransparency = 0.1

	local pageControlStroke = Instance.new("UIStroke", PageControl)
	pageControlStroke.Color = Color3.fromRGB(90, 90, 70)
	pageControlStroke.Thickness = 1

	local pageControlGradient = Instance.new("UIGradient", PageControl)
	pageControlGradient.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, Color3.fromRGB(28, 28, 34)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(38, 38, 46))
	}
	pageControlGradient.Rotation = 90
	pageControlGradient.Transparency = NumberSequence.new{
		NumberSequenceKeypoint.new(0, 0.06),
		NumberSequenceKeypoint.new(1, 0.12)
	}

	UICorner.CornerRadius = UDim.new(0, 4)
	UICorner.Parent = PageControl

	ControlList.Name = "ControlList"
	ControlList.Parent = PageControl
	ControlList.Active = true
	ControlList.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	ControlList.BackgroundTransparency = 1.000
	ControlList.BorderColor3 = Color3.fromRGB(27, 42, 53)
	ControlList.BorderSizePixel = 0
	ControlList.Position = UDim2.new(0, 0, 0, 30)
	ControlList.Size = UDim2.new(1, -5, 1, -30)
	ControlList.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
	ControlList.CanvasSize = UDim2.new(0, 0, 0, 0)
	ControlList.ScrollBarThickness = 5
	ControlList.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"

	UIListLayout.Parent = ControlList
	UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
	UIListLayout.Padding = UDim.new(0, 5)

	ControlTitle.Name = "GUITextColor"
	ControlTitle.Parent = PageControl
	ControlTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	ControlTitle.BackgroundTransparency = 1.000
	ControlTitle.Position = UDim2.new(0, 5, 0, 0)
	ControlTitle.Size = UDim2.new(1, 0, 0, 25)
	ControlTitle.Font = Enum.Font.GothamBold
	ControlTitle.Text = TitleNameMain
	ControlTitle.TextSize = 14.000
	ControlTitle.TextXAlignment = Enum.TextXAlignment.Left
	ControlTitle.TextColor3 = getgenv().UIColor["GUI Text Color"]

	local PageSearch = Instance.new("Frame")
	local PageSearchCorner = Instance.new("UICorner")
	local SearchFrame = Instance.new("Frame")
	local SearchIcon = Instance.new("ImageLabel")
	local SearchBox = Instance.new("TextBox")

	PageSearch.Name = "PageSearch"
	PageSearch.Parent = PageControl
	PageSearch.AnchorPoint = Vector2.new(1, 0)
	PageSearch.BackgroundColor3 = Color3.fromRGB(38, 38, 46)
	PageSearch.Position = UDim2.new(1, -5, 0, 5)
	PageSearch.Size = UDim2.new(0, 170, 0, 25)
	PageSearch.ClipsDescendants = true

	PageSearchCorner.Parent = PageSearch
	PageSearchCorner.CornerRadius = UDim.new(0, 4)

	SearchFrame.Name = "SearchFrame"
	SearchFrame.Parent = PageSearch
	SearchFrame.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
	SearchFrame.BackgroundTransparency = 1
	SearchFrame.Size = UDim2.new(0, 25, 1, 0)

	SearchIcon.Name = "SearchIcon"
	SearchIcon.Parent = SearchFrame
	SearchIcon.AnchorPoint = Vector2.new(0.5, 0.5)
	SearchIcon.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
	SearchIcon.BackgroundTransparency = 1
	SearchIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
	SearchIcon.Size = UDim2.new(0, 16, 0, 16)
	SearchIcon.Image = "rbxassetid://8154282545"
	SearchIcon.ImageColor3 = Color3.fromRGB(240, 240, 230)

    SearchBox.Name = "SearchBox"
    SearchBox.Parent = PageSearch
    SearchBox.Active = true
    SearchBox.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
    SearchBox.BackgroundTransparency = 1
    SearchBox.CursorPosition = -1
    SearchBox.Position = UDim2.new(0, 30, 0, 0)
    SearchBox.Size = UDim2.new(1, -30, 1, 0)
    SearchBox.Font = Enum.Font.GothamBold
    SearchBox.PlaceholderColor3 = Color3.fromRGB(170, 170, 160)
    SearchBox.PlaceholderText = "Search section or Function..."
    SearchBox.Text = ""
    SearchBox.TextColor3 = Color3.fromRGB(235, 235, 230)
    SearchBox.TextSize = 14
    SearchBox.TextXAlignment = Enum.TextXAlignment.Left

	MainPage.Name = "MainPage"
	MainPage.Parent = Concacmain
	MainPage.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	MainPage.BackgroundTransparency = 1.000
	MainPage.ClipsDescendants = true
	MainPage.Position = UDim2.new(0, 190, 0, 0)
	MainPage.Size = UDim2.new(0, 435, 0, 325)

	UIPage.Name = "UIPage"
	UIPage.Parent = MainPage
	UIPage.FillDirection = Enum.FillDirection.Vertical
	UIPage.SortOrder = Enum.SortOrder.LayoutOrder
	UIPage.EasingDirection = Enum.EasingDirection.InOut
	UIPage.EasingStyle = Enum.EasingStyle.Quart
	UIPage.Padding = UDim.new(0, 10)
	UIPage.TweenTime = getgenv().UIColor["Tween Animation 1 Speed"]

	UIListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		ControlList.CanvasSize = UDim2.new(0, 0, 0, UIListLayout.AbsoluteContentSize.Y + 5)
	end)

	local Shadow = Instance.new("ImageLabel", Main)
	Shadow.Name = "Shadow"
	Shadow.AnchorPoint = Vector2.new(0.5, 0.5)
	Shadow.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
	Shadow.BackgroundTransparency = 1
	Shadow.Position = UDim2.new(0.5, 0, 0.5, 0)
	Shadow.Size = UDim2.new(1, 40, 1, 40)
	Shadow.ZIndex = 0
	Shadow.Image = "rbxassetid://5028857084"
	Shadow.ImageTransparency = 0.35
	Shadow.ScaleType = Enum.ScaleType.Slice
	Shadow.SliceCenter = Rect.new(24, 24, 276, 276)

    -- Thêm biến để lưu thông tin section
    local sectionInfo = {}
    
    -- Tạo hàm GlobalSearch nếu chưa tồn tại
    if not GlobalSearch then
        GlobalSearch = function(searchText)
            searchText = string.lower(searchText)
            
            if searchText == "" then
                -- Hiển thị tất cả như cũ
                for _, control in pairs(getgenv().AllControls) do
                    control.TabButton.Visible = true
                    control.Section.Visible = true
                    control.Element.Visible = true
                end
                -- Hiển thị tất cả tab
                for _, tab in pairs(ControlList:GetChildren()) do
                    if not tab:IsA('UIListLayout') then
                        tab.Visible = true
                    end
                end
                return
            end
            
            -- Ẩn tất cả trước
            for _, control in pairs(getgenv().AllControls) do
                control.Section.Visible = false
                control.Element.Visible = false
            end
            
            -- Ẩn tất cả tab
            for _, tab in pairs(ControlList:GetChildren()) do
                if not tab:IsA('UIListLayout') then
                    tab.Visible = false
                end
            end
            
            -- Tạo bản đồ section
            local sectionsWithElements = {}
            local elementsInSection = {}
            
            -- Phân tích từng control
            for _, control in pairs(getgenv().AllControls) do
                local elementName = string.lower(control.Name or "")
                local sectionName = string.lower(control.SectionName or "")
                
                -- Kiểm tra phần tử (sử dụng string.find thay vì string.match)
                local elementFound = string.find(elementName, searchText, 1, true) ~= nil
                -- Kiểm tra section
                local sectionFound = string.find(sectionName, searchText, 1, true) ~= nil
                
                -- Tạo bản đồ section
                if not elementsInSection[control.Section] then
                    elementsInSection[control.Section] = {}
                end
                table.insert(elementsInSection[control.Section], {
                    control = control,
                    elementFound = elementFound,
                    sectionFound = sectionFound
                })
                
                -- Đánh dấu section có phần tử khớp
                if elementFound then
                    sectionsWithElements[control.Section] = true
                end
            end
            
            -- Xử lý hiển thị
            local foundTabs = {}
            
            for section, elements in pairs(elementsInSection) do
                local shouldShowSection = false
                local hasElementMatch = false
                
                -- Kiểm tra section có khớp không
                for _, elementInfo in ipairs(elements) do
                    if elementInfo.sectionFound then
                        shouldShowSection = true
                    end
                    if elementInfo.elementFound then
                        hasElementMatch = true
                    end
                end
                
                -- Logic hiển thị
                for _, elementInfo in ipairs(elements) do
                    local control = elementInfo.control
                    
                    if elementInfo.elementFound then
                        -- Phần tử khớp: hiển thị phần tử
                        control.Element.Visible = true
                        
                        -- Nếu section cũng khớp hoặc có phần tử khớp: hiện section
                        if elementInfo.sectionFound or hasElementMatch then
                            control.Section.Visible = true
                        end
                        
                        foundTabs[control.TabName] = true
                        control.TabButton.Visible = true
                    elseif elementInfo.sectionFound and not hasElementMatch then
                        -- Section khớp nhưng không có phần tử khớp: chỉ hiện section
                        control.Section.Visible = true
                        control.Element.Visible = false
                        
                        foundTabs[control.TabName] = true
                        control.TabButton.Visible = true
                    end
                end
            end
            
            -- Hiển thị các tab có kết quả
            for tabName, _ in pairs(foundTabs) do
                for _, tab in pairs(ControlList:GetChildren()) do
                    if not tab:IsA('UIListLayout') and string.find(tab.Name, tabName, 1, true) then
                        tab.Visible = true
                    end
                end
            end
            
            -- Nếu không tìm thấy gì cả, hiển thị thông báo
            if not next(foundTabs) then
                -- Có thể thêm thông báo "Không tìm thấy kết quả" ở đây nếu muốn
            end
        end
    end
    
    -- Kết nối sự kiện search (giữ nguyên)
    SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
        GlobalSearch(SearchBox.Text)
    end)

	local Main_Function = {}

	local LayoutOrderBut = -1
	local LayoutOrder = -1
	local PageCounter = 1

	function Main_Function:AddTab(PageName)

		local Page_Name = tostring(PageName)
		local Page_Title = Page_Name

		LayoutOrder = LayoutOrder + 1
		LayoutOrderBut = LayoutOrderBut + 1

		--Control 
		local PageName = Instance.new("Frame")
		local Frame = Instance.new("Frame")
		local TabNameCorner = Instance.new("UICorner")
		local Line = Instance.new("Frame")
		local InLine = Instance.new("Frame")
		local LineCorner = Instance.new("UICorner")
		local TabTitleContainer = Instance.new("Frame")
		local TabTitle = Instance.new("TextLabel")
		local PageButton = Instance.new("TextButton")


		PageName.Name = Page_Name .. "_Control"
		PageName.Parent = ControlList
		PageName.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageName.BackgroundTransparency = 1.000
		PageName.Size = UDim2.new(1, -10, 0, 25)
		PageName.LayoutOrder = LayoutOrderBut

		Frame.Parent = PageName
		Frame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		Frame.BackgroundTransparency = 1.000
		Frame.Position = UDim2.new(0, 5, 0, 0)
		Frame.Size = UDim2.new(1, -5, 1, 0)

		TabNameCorner.CornerRadius = UDim.new(0, 4)
		TabNameCorner.Name = "TabNameCorner"
		TabNameCorner.Parent = Frame

		Line.Name = "Line"
		Line.Parent = Frame
		Line.AnchorPoint = Vector2.new(0, 0.5)
		Line.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		Line.BackgroundTransparency = 1.000
		Line.Position = UDim2.new(0, 0, 0.5, 0)
		Line.Size = UDim2.new(0, 14, 1, 0)

		InLine.Name = "PageInLine"
		InLine.Parent = Line
		InLine.AnchorPoint = Vector2.new(0.5, 0.5)
		InLine.BorderSizePixel = 0
		InLine.Position = UDim2.new(0.5, 0, 0.5, 0)
		InLine.Size = UDim2.new(1, -10, 1, -10)
		InLine.BackgroundColor3 = getgenv().UIColor["Page Selected Color"]
		InLine.BackgroundTransparency = 1.000

		LineCorner.Name = "LineCorner"
		LineCorner.Parent = InLine

		TabTitleContainer.Name = "TabTitleContainer"
		TabTitleContainer.Parent = Frame
		TabTitleContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TabTitleContainer.BackgroundTransparency = 1.000
		TabTitleContainer.Position = UDim2.new(0, 15, 0, 0)
		TabTitleContainer.Size = UDim2.new(1, -15, 1, 0)

		TabTitle.Name = "GUITextColor"
		TabTitle.Parent = TabTitleContainer
		TabTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TabTitle.BackgroundTransparency = 1.000
		TabTitle.Size = UDim2.new(1, 0, 1, 0)
		TabTitle.Font = Enum.Font.GothamBold
		TabTitle.Text = Page_Name
		TabTitle.TextColor3 = Color3.fromRGB(230, 230, 230)
		TabTitle.TextSize = 14.000
		TabTitle.TextXAlignment = Enum.TextXAlignment.Left
		TabTitle.TextColor3 = getgenv().UIColor["GUI Text Color"]

		PageButton.Name = "PageButton"
		PageButton.Parent = PageName
		PageButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageButton.BackgroundTransparency = 1.000
		PageButton.Size = UDim2.new(1, 0, 1, 0)
		PageButton.Font = Enum.Font.SourceSans
		PageButton.Text = ""
		PageButton.TextColor3 = Color3.fromRGB(0, 0, 0)
		PageButton.TextSize = 14.000

		-- Container

		local PageContainer = Instance.new("Frame")
		local UICorner = Instance.new("UICorner")
		local PageTitle = Instance.new("TextLabel")
		local PageList = Instance.new("ScrollingFrame")
		local Pagelistlayout = Instance.new("UIListLayout")

		local CurrentPage = PageCounter
		PageCounter = PageCounter + 1
		PageContainer.Name = "Page" .. CurrentPage
		PageContainer.Parent = MainPage
		PageContainer.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
		PageContainer.Position = UDim2.new(0, 190, 0, 30)
		PageContainer.Size = UDim2.new(0, 435, 0, 325)
		PageContainer.LayoutOrder = LayoutOrder
		PageContainer.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]

		UICorner.CornerRadius = UDim.new(0, 4)
		UICorner.Parent = PageContainer

		PageTitle.Name = "GUITextColor"
		PageTitle.Parent = PageContainer
		PageTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageTitle.BackgroundTransparency = 1.000
		PageTitle.Position = UDim2.new(0, 5, 0, 0)
		PageTitle.Size = UDim2.new(1, 0, 0, 25)
		PageTitle.Font = Enum.Font.GothamBold
		PageTitle.Text = Page_Title
		PageTitle.TextSize = 16.000
		PageTitle.TextXAlignment = Enum.TextXAlignment.Left
		PageTitle.TextColor3 = getgenv().UIColor["GUI Text Color"]

		PageList.Name = "PageList"
		PageList.Parent = PageContainer
		PageList.Active = true
		PageList.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageList.BackgroundTransparency = 1.000
		PageList.BorderColor3 = Color3.fromRGB(27, 42, 53)
		PageList.BorderSizePixel = 0
		PageList.Position = UDim2.new(0, 5, 0, 30)
		PageList.Size = UDim2.new(1, -10, 1, -30)
		PageList.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
		PageList.ScrollBarThickness = 5
		PageList.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
		PageList.ScrollingEnabled = true
		PageList.VerticalScrollBarInset = Enum.ScrollBarInset.Always

		Pagelistlayout.Name = "Pagelistlayout"
		Pagelistlayout.Parent = PageList
		Pagelistlayout.SortOrder = Enum.SortOrder.LayoutOrder
		Pagelistlayout.Padding = UDim.new(0, 5)
		Pagelistlayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
			PageList.CanvasSize = UDim2.new(0, 0, 0, Pagelistlayout.AbsoluteContentSize.Y)
		end)

		local PageSearch = Instance.new("Frame")
		local PageSearchCorner = Instance.new("UICorner")
		local SearchFrame = Instance.new("Frame")
		local SearchIcon = Instance.new("ImageLabel")
		local SearchButton = Instance.new("TextButton")
		local SearchBox = Instance.new("TextBox")

		PageSearch.Name = "Page Search"
		PageSearch.Parent = PageContainer
		PageSearch.AnchorPoint = Vector2.new(1, 0)
		PageSearch.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
		PageSearch.Position = UDim2.new(1, -5, 0, 5)
		PageSearch.Size = UDim2.new(0, 20, 0, 20)
		PageSearch.ClipsDescendants = true

		PageSearchCorner.CornerRadius = UDim.new(0, 2)
		PageSearchCorner.Name = "PageSearchCorner"
		PageSearchCorner.Parent = PageSearch

		SearchFrame.Name = "SearchFrame"
		SearchFrame.Parent = PageSearch
		SearchFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchFrame.BackgroundTransparency = 1.000
		SearchFrame.Size = UDim2.new(0, 20, 0, 20)

		SearchIcon.Name = "SearchIcon"
		SearchIcon.Parent = SearchFrame
		SearchIcon.AnchorPoint = Vector2.new(0.5, 0.5)
		SearchIcon.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchIcon.BackgroundTransparency = 1.000
		SearchIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
		SearchIcon.Size = UDim2.new(0, 16, 0, 16)
		SearchIcon.Image = "rbxassetid://8154282545"
		SearchIcon.ImageColor3 = getgenv().UIColor["Search Icon Color"]

		SearchButton.Name = "Search Button"
		SearchButton.Parent = SearchFrame
		SearchButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchButton.BackgroundTransparency = 1.000
		SearchButton.Size = UDim2.new(1, 0, 1, 0)
		SearchButton.Font = Enum.Font.SourceSans
		SearchButton.Text = ""
		SearchButton.TextColor3 = Color3.fromRGB(0, 0, 0)
		SearchButton.TextSize = 14.000

		SearchBox.Name = "Search Box"
		SearchBox.Parent = PageSearch
		SearchBox.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchBox.BackgroundTransparency = 1.000
		SearchBox.Position = UDim2.new(0, 30, 0, 0)
		SearchBox.Size = UDim2.new(1, -30, 1, 0)
		SearchBox.Font = Enum.Font.GothamBold
		SearchBox.Text = ""
		SearchBox.TextSize = 14.000
		SearchBox.TextXAlignment = Enum.TextXAlignment.Left
		SearchBox.PlaceholderText = "Search Section name"
		SearchBox.PlaceholderColor3 = getgenv().UIColor["Placeholder Text Color"]
		SearchBox.TextColor3 = getgenv().UIColor["Text Color"]
		
		local Openned = false 

		SearchButton.MouseEnter:Connect(function()
			TweenService:Create(SearchIcon, TweenInfo.new(getgenv().UIColor["Tween Animation 3 Speed"]), {
				ImageColor3 = getgenv().UIColor["Search Icon Highlight Color"]
			}):Play()
		end)

		SearchButton.MouseLeave:Connect(function()
			TweenService:Create(SearchIcon, TweenInfo.new(getgenv().UIColor["Tween Animation 3 Speed"]), {
				ImageColor3 = getgenv().UIColor["Search Icon Color"]
			}):Play()
		end)

		SearchButton.MouseButton1Click:Connect(function()
			Openned = not Openned
			local size = Openned and UDim2.new(0, 175, 0, 20) or  UDim2.new(0, 20, 0, 20)
			game.TweenService:Create(PageSearch, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
				Size = size
			}):Play()
		end)

		local function hideOtherFrame()
			for i, v in next, PageList:GetChildren() do 
				if not v:IsA('UIListLayout') then 
					v.Visible = false
				end
			end
		end
		
		local function showFrameName()
			for i, v in pairs(PageList:GetChildren()) do
				if not v:IsA('UIListLayout') then 
					if string.find(string.lower(v.Name), string.lower(SearchBox.Text)) then 
						v.Visible = true
					end
				end
			end
		end
		
		SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
			hideOtherFrame()
			showFrameName()
		end)

		for i, v in pairs(ControlList:GetChildren()) do
			if not (v:IsA('UIListLayout')) then
				if i == 2 then 
					v.Frame.Line.PageInLine.BackgroundTransparency = 0
				end
			end
		end

		PageButton.MouseButton1Click:Connect(function()
			if tostring(UIPage.CurrentPage) == PageContainer.Name then 
				return
			end

			for i, v in pairs(MainPage:GetChildren()) do
				if not (v:IsA('UIPageLayout')) and not (v:IsA('UICorner')) then
					v.Visible = false
				end
			end

			PageContainer.Visible = true 
			UIPage:JumpTo(PageContainer)

			for i, v in next, ControlList:GetChildren() do
				if not (v:IsA('UIListLayout')) then
					if v.Name == Page_Name .. "_Control" then 
						TweenService:Create(v.Frame.Line.PageInLine, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
							BackgroundTransparency = 0
						}):Play()
					else
						TweenService:Create(v.Frame.Line.PageInLine, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
							BackgroundTransparency = 1
						}):Play()
					end
				end
			end
		end)

		local pageFunction = {}

		function pageFunction:AddSection(Section_Name, Toggleable, SectionGap, SectionColor)
			local Toggleable = Toggleable or false
			local Section = Instance.new("Frame")
			local UICorner = Instance.new("UICorner")
			local Topsec = Instance.new("Frame")
			local Sectiontitle = Instance.new("TextLabel")
			local Linesec = Instance.new("Frame")
			local UIGradient = Instance.new("UIGradient")
			local SectionList = Instance.new("UIListLayout")
			
			Section.Name = Section_Name .. "_Dot"
			Section.Parent = PageList
			Section.Size = UDim2.new(1, -5, 0, 30)
			Section.BackgroundColor3 = Color3.fromRGB(48, 48, 56)
			Section.BackgroundTransparency = 0.25
			Section.ClipsDescendants = true

			local sectionStroke = Instance.new("UIStroke", Section)
			sectionStroke.Color = Color3.fromRGB(90, 90, 70)
			sectionStroke.Thickness = 1

			local sectionGradient = Instance.new("UIGradient", Section)
			sectionGradient.Color = ColorSequence.new{
				ColorSequenceKeypoint.new(0, Color3.fromRGB(38, 38, 46)),
				ColorSequenceKeypoint.new(1, Color3.fromRGB(48, 48, 56))
			}
			sectionGradient.Rotation = 90
			sectionGradient.Transparency = NumberSequence.new{
				NumberSequenceKeypoint.new(0, 0.05),
				NumberSequenceKeypoint.new(1, 0.15)
			}

			UICorner.CornerRadius = UDim.new(0, 4)
			UICorner.Parent = Section

			Topsec.Name = "Topsec"
			Topsec.Parent = Section
			Topsec.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
			Topsec.BackgroundTransparency = 1.000
			Topsec.Size = UDim2.new(0, 415, 0, 30)

			Sectiontitle.Name = "Sectiontitle"
			Sectiontitle.Parent = Topsec
			Sectiontitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
			Sectiontitle.BackgroundTransparency = 1.000
			Sectiontitle.Size = UDim2.new(1, 0, 1, 0)
			Sectiontitle.Font = Enum.Font.GothamBold
			Sectiontitle.Text = Section_Name
			Sectiontitle.TextSize = 14.000
			Sectiontitle.TextColor3 = getgenv().UIColor["Section Text Color"]

			Linesec.Name = "Linesec"
			Linesec.Parent = Topsec
			Linesec.AnchorPoint = Vector2.new(0.5, 1)
			Linesec.BorderSizePixel = 0
			Linesec.Position = UDim2.new(0.5, 0, 1, -2)
			Linesec.Size = UDim2.new(1, -10, 0, 2)
			Linesec.BackgroundColor3 = getgenv().UIColor["Section Underline Color"]

			local LineShadow = Instance.new("ImageLabel", Linesec)
			LineShadow.Name = "LineShadow"
			LineShadow.AnchorPoint = Vector2.new(0.5, 0.5)
			LineShadow.BackgroundColor3 = Color3.fromRGB(163,162,165)
			LineShadow.BackgroundTransparency = 1
			LineShadow.Position = UDim2.new(0.5, 0, 0.5, 0)
			LineShadow.Size = UDim2.new(1, 8, 1, 8)
			LineShadow.ZIndex = 0
			LineShadow.Image = "rbxassetid://5028857084"
			LineShadow.ImageTransparency = 0.6
			LineShadow.ScaleType = Enum.ScaleType.Slice
			LineShadow.SliceCenter = Rect.new(24, 24, 276, 276)

			UIGradient.Transparency = NumberSequence.new{
				NumberSequenceKeypoint.new(0, 1),
				NumberSequenceKeypoint.new(0.5, 0),
				NumberSequenceKeypoint.new(0.51, 0.02),
				NumberSequenceKeypoint.new(1, 1)
			}
			UIGradient.Parent = Linesec

			SectionList.Name = "SectionList"
			SectionList.Parent = Section
			SectionList.SortOrder = Enum.SortOrder.LayoutOrder
			SectionList.Padding = UDim.new(0, 5)

			local SizeSectionY
			local sectionIsVisible = false
			if Toggleable then
				local VisibilitySectionFrame = Instance.new("Frame")
				local VisibilitySectionFrameCorner = Instance.new("UICorner")
				local visibility = Instance.new("ImageButton")
				local visibility_off = Instance.new("ImageButton")
				local VisibilityButton = Instance.new("TextButton")
				VisibilityButton.Name = "VisibilityButton"
				VisibilityButton.Parent = Topsec
				VisibilityButton.AnchorPoint = Vector2.new(1, 0.5)
				VisibilityButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
				VisibilityButton.BackgroundTransparency = 1.000
				VisibilityButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
				VisibilityButton.BorderSizePixel = 0
				VisibilityButton.Font = Enum.Font.SourceSans
				VisibilityButton.Text = ""
				VisibilityButton.TextColor3 = Color3.fromRGB(0, 0, 0)
				VisibilityButton.TextSize = 14.000
				VisibilityButton.ZIndex = 2
				VisibilityButton.Position = UDim2.new(1, -5, 0.5, 0)
				VisibilityButton.Size = UDim2.new(0, 20, 0, 20)
				VisibilitySectionFrame.Name = "VisibilitySectionFrame"
				VisibilitySectionFrame.Parent = Topsec
				VisibilitySectionFrame.AnchorPoint = Vector2.new(1, 0.5)
				VisibilitySectionFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
				VisibilitySectionFrame.BorderColor3 = Color3.fromRGB(0, 0, 0)
				VisibilitySectionFrame.BorderSizePixel = 0
				VisibilitySectionFrame.Position = UDim2.new(1, -5, 0.5, 0)
				VisibilitySectionFrame.Size = UDim2.new(0, 20, 0, 20)
				VisibilitySectionFrameCorner.CornerRadius = UDim.new(0, 4)
				VisibilitySectionFrameCorner.Name = "VisibilitySectionFrameCorner"
				VisibilitySectionFrameCorner.Parent = VisibilitySectionFrame
				visibility.Name = "visibility"
				visibility.Parent = VisibilitySectionFrame
				visibility.AnchorPoint = Vector2.new(0.5, 0.5)
				visibility.BackgroundTransparency = 1.000
				visibility.LayoutOrder = 4
				visibility.Position = UDim2.new(0.5, 0, 0.5, 0)
				visibility.Size = UDim2.new(1, -4, 1, -4)
				visibility.ZIndex = 2
				visibility.Image = "rbxassetid://3926307971"
				visibility.ImageRectOffset = Vector2.new(84, 44)
				visibility.ImageRectSize = Vector2.new(36, 36)
				visibility.ImageTransparency = 1
				visibility_off.Name = "visibility_off"
				visibility_off.Parent = VisibilitySectionFrame
				visibility_off.AnchorPoint = Vector2.new(0.5, 0.5)
				visibility_off.BackgroundTransparency = 1.000
				visibility_off.LayoutOrder = 4
				visibility_off.Position = UDim2.new(0.5, 0, 0.5, 0)
				visibility_off.Size = UDim2.new(1, -4, 1, -4)
				visibility_off.ZIndex = 2
				visibility_off.Image = "rbxassetid://3926307971"
				visibility_off.ImageRectOffset = Vector2.new(564, 44)
				visibility_off.ImageRectSize = Vector2.new(36, 36)
				visibility_off.ImageTransparency = 0
				VisibilityButton.MouseButton1Down:Connect(function()
					sectionIsVisible = not sectionIsVisible
					TweenService:Create(visibility, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"] / 2), {
						ImageTransparency = sectionIsVisible and 0 or 1
					}):Play()
					wait(getgenv().UIColor["Tween Animation 1 Speed"] / 4)
					TweenService:Create(visibility_off, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"] / 2), {
						ImageTransparency = sectionIsVisible and 1 or 0
					}):Play()
					TweenService:Create(Section, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
						Size =  UDim2.new(1, -5, 0, (sectionIsVisible and SizeSectionY or 30))
					}):Play()
				end)
			end
			if SectionGap then
				local SectionGap = Instance.new("Frame")
				SectionGap.Name = "SectionGap"
				SectionGap.Parent = PageList
				SectionGap.Size = UDim2.new(1, -5, 0, 30)
				SectionGap.ClipsDescendants = true
				SectionGap.Transparency = 1
			end

			SectionList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
				if (not Toggleable) then
					Section.Size = UDim2.new(1, -5, 0, SectionList.AbsoluteContentSize.Y + 5)
				end
				SizeSectionY = SectionList.AbsoluteContentSize.Y + 5
				if sectionIsVisible then
					TweenService:Create(Section, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
						Size =  UDim2.new(1, -5, 0, SizeSectionY)
					}):Play()
				end
			end)
			local sectionFunction = {}
			function sectionFunction:AddToggle(idk,Setting)
				local Title = tostring(Setting.Text or Setting.Title) or ""
				local Desc = Setting.Desc or Setting.Description
				local Default = Setting.Default
				if Default == nil then
					Default = false
				end
				local Callback = Setting.Callback
				local ToggleFrame = Instance.new("Frame")
				local TogFrame1 = Instance.new("Frame")
				local checkbox = Instance.new("ImageLabel")
				local check = Instance.new("Frame")
				local ToggleDesc = Instance.new("TextLabel")
				local ToggleTitle = Instance.new("TextLabel")
				local ToggleBg = Instance.new("Frame")
				local ToggleCorner = Instance.new("UICorner")
				local ToggleButton = Instance.new("TextButton")
				local ToggleList = Instance.new("UIListLayout")
				ToggleFrame.Name = "ToggleFrame"
				ToggleFrame.Parent = Section
				ToggleFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleFrame.BackgroundTransparency = 1.000
				ToggleFrame.Position = UDim2.new(0, 0, 0.300000012, 0)
				ToggleFrame.Size = UDim2.new(1, 0 , 0, 0)
				ToggleFrame.AutomaticSize = Enum.AutomaticSize.Y
				TogFrame1.Name = "TogFrame1"
				TogFrame1.Parent = ToggleFrame
				TogFrame1.AnchorPoint = Vector2.new(0.5, 0.5)
				TogFrame1.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				TogFrame1.BackgroundTransparency = 1.000
				TogFrame1.Position = UDim2.new(0.5, 0, 0.5, 0)
				TogFrame1.Size = UDim2.new(1, -10, 0, 0)
				TogFrame1.AutomaticSize = Enum.AutomaticSize.Y
				checkbox.Name = "checkbox"
				checkbox.Parent = TogFrame1
				checkbox.AnchorPoint = Vector2.new(1, 0.5)
				checkbox.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				checkbox.BackgroundTransparency = 1.000
				checkbox.Position = UDim2.new(1, -5, 0.5, 3)
				checkbox.Size = UDim2.new(0, 25, 0, 25)
				checkbox.Image = "rbxassetid://4552505888"
				checkbox.ImageColor3 = getgenv().UIColor["Toggle Border Color"]
				check.Name = "check"
				check.Parent = checkbox
				check.AnchorPoint = Vector2.new(0.5, 0.5)
				check.BackgroundColor3 = Color3.fromRGB(255, 43, 43)
				check.Position = UDim2.new(0.5, 0, 0.5, 0)
				local cac = 5
				if Desc then
					cac = 0
					ToggleDesc.Name = "ToggleDesc"
					ToggleDesc.Parent = TogFrame1
					ToggleDesc.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
					ToggleDesc.BackgroundTransparency = 1.000
					ToggleDesc.Position = UDim2.new(0, 15, 0, 20)
					ToggleDesc.Size = UDim2.new(1, -50, 0, 0)
					ToggleDesc.Font = Enum.Font.GothamBlack
					ToggleDesc.Text = Desc
					ToggleDesc.TextSize = 13.000
					ToggleDesc.TextWrapped = true
					ToggleDesc.TextXAlignment = Enum.TextXAlignment.Left
					ToggleDesc.RichText = true
					ToggleDesc.AutomaticSize = Enum.AutomaticSize.Y
					ToggleDesc.TextColor3 = getgenv().UIColor["Toggle Desc Color"]
				else
					ToggleDesc.Text = ''
				end
				ToggleTitle.Name = "TextColor"
				ToggleTitle.Parent = TogFrame1
				ToggleTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleTitle.BackgroundTransparency = 1.000
				ToggleTitle.Position = UDim2.new(0, 10, 0, cac)
				ToggleTitle.Size = UDim2.new(1, -10, 0, 20)
				ToggleTitle.Font = Enum.Font.GothamBlack
				ToggleTitle.Text = Title
				ToggleTitle.TextSize = 14.000
				ToggleTitle.TextXAlignment = Enum.TextXAlignment.Left
				ToggleTitle.TextYAlignment = Enum.TextYAlignment.Center
				ToggleTitle.RichText = true
				ToggleTitle.AutomaticSize = Enum.AutomaticSize.Y
				ToggleTitle.TextColor3 = getgenv().UIColor["Text Color"]
				ToggleBg.Name = "Background1"
				ToggleBg.Parent = TogFrame1
				ToggleBg.Size = UDim2.new(1, 0, 1, 6)
				ToggleBg.ZIndex = 0
				ToggleBg.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
				ToggleBg.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
				ToggleCorner.CornerRadius = UDim.new(0, 4)
				ToggleCorner.Name = "ToggleCorner"
				ToggleCorner.Parent = ToggleBg
				ToggleButton.Name = "ToggleButton"
				ToggleButton.Parent = TogFrame1
				ToggleButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleButton.BackgroundTransparency = 1.000
				ToggleButton.AnchorPoint = Vector2.new(1, 0.5)
				ToggleButton.Size = UDim2.new(0, 25, 0, 25)
				ToggleButton.Position = UDim2.new(1, -5, 0.5, 3)
				ToggleButton.Font = Enum.Font.SourceSans
				ToggleButton.Text = ""
				ToggleButton.TextColor3 = Color3.fromRGB(0, 0, 0)
				ToggleButton.TextSize = 14.000
				ToggleList.Name = "ToggleList"
				ToggleList.Parent = ToggleFrame
				ToggleList.HorizontalAlignment = Enum.HorizontalAlignment.Center
				ToggleList.SortOrder = Enum.SortOrder.LayoutOrder
				ToggleList.VerticalAlignment = Enum.VerticalAlignment.Center
				ToggleList.Padding = UDim.new(0, 5)
				local function ChangeStage(val)
					local csize = val and UDim2.new(0.5, 0, 0.5, 0) or UDim2.new(0, 0, 0, 0)
					local pos = val and UDim2.new(0.5, 0, 0.5, 0) or UDim2.new(0.5, 0, 0.5, 0)
					local apos = val and Vector2.new(0.5, 0.5) or Vector2.new(0.5, 0.5)
					game.TweenService:Create(check, TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
						Size = csize,
						Position = pos,
						AnchorPoint = apos
					}):Play()
				end
				ChangeStage(Default)
				local function ButtonClick()
					Default = not Default
				    ChangeStage(Default)
				    if Callback then
				        pcall(Callback, Default)
				    end
				end
				ToggleButton.MouseButton1Down:Connect(function()
					ButtonClick()
				end)
				local toggleFunction = {}
				function toggleFunction.SetStage(value)
					if value ~= Default then
						ButtonClick()
					end
				end
				local controlData = {
                    Name = Title,
                    Section = Section,
                    Element = ToggleFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
                if Callback and Default ~= nil then
                    pcall(Callback, Default)
                end
                
				return toggleFunction
			end
        function sectionFunction:AddButton(Setting, Callback)
        	local Title = Setting.Title or Setting.Text or ""
        	local Callback = Setting.Callback or Setting.Func or function() end
            local Button = Instance.new("Frame")
            local RowBG_1 = Instance.new("Frame")
            local UICorner_1 = Instance.new("UICorner")
            local RowHover_1 = Instance.new("Frame")
            local UICorner_2 = Instance.new("UICorner")
            local TextColor_1 = Instance.new("TextLabel")
            local ClickArea_1 = Instance.new("Frame")
            local UICorner_3 = Instance.new("UICorner")
            local UIGradient_1 = Instance.new("UIGradient")
            local ImageLabel_1 = Instance.new("ImageLabel")
            local Frame_1 = Instance.new("Frame")
            local UICorner_4 = Instance.new("UICorner")
            local UIScale_1 = Instance.new("UIScale")
            local Button_1 = Instance.new("TextButton")
            
            Button.Name = "Button"
            Button.Parent = Section
            Button.BackgroundColor3 = Color3.fromRGB(163,162,165)
            Button.BackgroundTransparency = 1
            Button.Size = UDim2.new(1, 0,0, 40)
             
            RowBG_1.Name = "RowBG"
            RowBG_1.Parent = Button
            RowBG_1.AnchorPoint = Vector2.new(0.5, 0.5)
            RowBG_1.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
            RowBG_1.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
            RowBG_1.Position = UDim2.new(0.5, 0,0.5, 0)
            RowBG_1.Size = UDim2.new(1, -10,1, 0)
             
            UICorner_1.Parent = RowBG_1
            UICorner_1.CornerRadius = UDim.new(0,10)
             
            RowHover_1.Name = "RowHover"
            RowHover_1.Parent = RowBG_1
            RowHover_1.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
            RowHover_1.BackgroundTransparency = 1
            RowHover_1.Size = UDim2.new(1, 0,1, 0)
            RowHover_1.ZIndex = 2
             
            UICorner_2.Parent = RowHover_1
            UICorner_2.CornerRadius = UDim.new(0,10)
             
            TextColor_1.Name = "TextColor"
            TextColor_1.Parent = RowBG_1
             TextColor_1.BackgroundColor3 = Color3.fromRGB(163,162,165)
             TextColor_1.BackgroundTransparency = 1
             TextColor_1.Position = UDim2.new(0, 12,0, 0)
             TextColor_1.Size = UDim2.new(1, -110,1, 0)
             TextColor_1.Font = Enum.Font.GothamBold
             TextColor_1.Text = Title
             TextColor_1.TextColor3 = getgenv().UIColor["GUI Text Color"]
             TextColor_1.TextSize = 14
             TextColor_1.TextStrokeTransparency = 0.8500000238418579
             TextColor_1.TextXAlignment = Enum.TextXAlignment.Left
             
             ClickArea_1.Name = "ClickArea"
             ClickArea_1.Parent = RowBG_1
             ClickArea_1.AnchorPoint = Vector2.new(1, 0.5)
             ClickArea_1.BackgroundColor3 = Color3.fromRGB(255, 43, 43)
             ClickArea_1.Position = UDim2.new(1, -8,0.5, 0)
             ClickArea_1.Size = UDim2.new(0, 94,0, 30)
             ClickArea_1.ClipsDescendants = true  -- THÊM DÒNG NÀY: Ngăn ripple tràn ra
             
             UICorner_3.Parent = ClickArea_1
             UICorner_3.CornerRadius = UDim.new(0,12)
             
             UIGradient_1.Parent = ClickArea_1
             UIGradient_1.Color = ColorSequence.new{
                 ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 99, 99)), 
                 ColorSequenceKeypoint.new(0.4, Color3.fromRGB(255, 43, 43)), 
                 ColorSequenceKeypoint.new(0.6, Color3.fromRGB(220, 38, 38)), 
                 ColorSequenceKeypoint.new(1, Color3.fromRGB(185, 28, 28))
             }
             UIGradient_1.Rotation = 90
             
             ImageLabel_1.Parent = ClickArea_1
             ImageLabel_1.AnchorPoint = Vector2.new(0.5, 0.5)
             ImageLabel_1.BackgroundColor3 = Color3.fromRGB(163,162,165)
             ImageLabel_1.BackgroundTransparency = 1
             ImageLabel_1.Position = UDim2.new(0.5, 0,0.5, 0)
             ImageLabel_1.Size = UDim2.new(1, 14,1, 14)
             ImageLabel_1.ZIndex = 0
             ImageLabel_1.Image = "rbxassetid://5028857084"
             ImageLabel_1.ImageTransparency = 0.7
             ImageLabel_1.ScaleType = Enum.ScaleType.Slice
             ImageLabel_1.SliceCenter = Rect.new(24, 24, 276, 276)
             
             Frame_1.Parent = ClickArea_1
             Frame_1.AnchorPoint = Vector2.new(0.5, 0)
             Frame_1.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
             Frame_1.BackgroundTransparency = 0.8
             Frame_1.Position = UDim2.new(0.5, 0,0, 2)
             Frame_1.Size = UDim2.new(1, -6,0, 10)
             Frame_1.ZIndex = 2
             
             UICorner_4.Parent = Frame_1
             UICorner_4.CornerRadius = UDim.new(0,10)
             
             UIScale_1.Parent = ClickArea_1
             
             Button_1.Name = "Button"
             Button_1.Parent = ClickArea_1
             Button_1.Active = true
             Button_1.AutoButtonColor = false
             Button_1.BackgroundColor3 = Color3.fromRGB(163,162,165)
             Button_1.BackgroundTransparency = 1
             Button_1.Size = UDim2.new(1, 0,1, 0)
             Button_1.Font = Enum.Font.GothamBold
             Button_1.Text = "Click"
             Button_1.TextColor3 = Color3.fromRGB(240, 240, 240)
             Button_1.TextSize = 13

             -- UIScale mặc định
             UIScale_1.Scale = 1
             
             -- HOVER (chỉ phóng to)
             local scaleHover = TweenService:Create(UIScale_1, TweenInfo.new(0.12, Enum.EasingStyle.Sine), { Scale = 1.05 })
             local scaleNormal = TweenService:Create(UIScale_1, TweenInfo.new(0.12, Enum.EasingStyle.Sine), { Scale = 1 })
             
             Button_1.MouseEnter:Connect(function()
             	scaleHover:Play()
             end)
             
             Button_1.MouseLeave:Connect(function()
             	scaleNormal:Play()
             end)
             
                Button_1.MouseButton1Down:Connect(function()
                    
                    -- Lấy kích thước thực tế của ClickArea
                    local w = ClickArea_1.AbsoluteSize.X
                    local h = ClickArea_1.AbsoluteSize.Y
                    
                    -- Tạo ripple với hình dạng bo góc giống button (chữ nhật bo góc)
                    local ripple = Instance.new("Frame")
                    ripple.AnchorPoint = Vector2.new(0.5, 0.5)
                    ripple.Position = UDim2.new(0.5, 0, 0.5, 0)
                    ripple.Size = UDim2.new(0, 0, 0, 0)
                    ripple.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                    ripple.BackgroundTransparency = 0.6
                    ripple.ZIndex = 20
                    ripple.Parent = ClickArea_1
                    
                    -- Tạo UICorner cho ripple với bo góc y hệt button
                    local rippleCorner = Instance.new("UICorner")
                    rippleCorner.CornerRadius = UICorner_3.CornerRadius -- Lấy góc bo từ button
                    rippleCorner.Parent = ripple
                    
                    -- Animation ripple mở rộng từ tâm ra đầy đủ button
                    local rippleTween = TweenService:Create(
                        ripple,
                        TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
                        {
                            Size = UDim2.new(1, 0, 1, 0),
                            BackgroundTransparency = 1,
                            Position = UDim2.new(0.5, 0, 0.5, 0)
                        }
                    )
                    
                    rippleTween:Play()
                    rippleTween.Completed:Connect(function()
                        ripple:Destroy()
                    end)
                    
                    Callback()
                end)
                local f = {}
                function f:SetTitle(vl)
                    TextColor_1.Text = vl
                end
                local controlData = {
                    Name = Title,
                    Section = Section,
                    Element = Button,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
                return f
            end
        
			function sectionFunction:AddLabel(text)
				local Title = text
                local LabelFrame = Instance.new("Frame")
                local LabelBG = Instance.new("Frame")
                local UICorner = Instance.new("UICorner")
                local TextColor = Instance.new("TextLabel")
                
                LabelFrame.Name = "LabelFrame"
                LabelFrame.Parent = Section
                LabelFrame.AutomaticSize = Enum.AutomaticSize.Y
                LabelFrame.BackgroundColor3 = Color3.fromRGB(163,162,165)
                LabelFrame.BackgroundTransparency = 1
                LabelFrame.Size = UDim2.new(1, 0,0, 0)
                
                LabelBG.Name = "LabelBG"
                LabelBG.Parent = LabelFrame
                LabelBG.AnchorPoint = Vector2.new(0.5, 0)
                LabelBG.AutomaticSize = Enum.AutomaticSize.Y
                LabelBG.BackgroundColor3 = Color3.fromRGB(38,38,46)
                LabelBG.BackgroundTransparency = 0.25
                LabelBG.Position = UDim2.new(0.5, 0,0, 0)
                LabelBG.Size = UDim2.new(1, -10,0, -10)
                
                UICorner.Parent = LabelBG
                UICorner.CornerRadius = UDim.new(0,6)
                
                
                TextColor.Name = "TextColor"
                TextColor.Parent = LabelBG
                TextColor.AutomaticSize = Enum.AutomaticSize.Y
                TextColor.BackgroundColor3 = Color3.fromRGB(163,162,165)
                TextColor.BackgroundTransparency = 1
                TextColor.Position = UDim2.new(0, 12,0, 6)
                TextColor.Size = UDim2.new(1, -24,1, -12)
                TextColor.Font = Enum.Font.GothamMedium
                TextColor.Text = Title
                TextColor.TextColor3 = Color3.fromRGB(240,240,230)
                TextColor.TextSize = 14
                TextColor.TextStrokeTransparency = 0.8500000238418579
                TextColor.TextWrapped = true
                TextColor.TextXAlignment = Enum.TextXAlignment.Left
				local labelFunction = {}
				function labelFunction:SetText(text)
					TextColor.Text = text
				end
				function labelFunction.SetColor(color)
					TextColor.TextColor3 = color
				end
				local controlData = {
                    Name = Title,
                    Section = Section,
                    Element = LabelFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
				return labelFunction
			end
            function sectionFunction:AddDropdownSection(Setting)
                local Title = tostring(Setting.Text or Setting.Title or "")
                local Search = Setting.Search or false
              
                local DropdownFrame = Instance.new("Frame")
                local Dropdownbg = Instance.new("Frame")
                local Dropdowncorner = Instance.new("UICorner")
                local Topdrop = Instance.new("Frame")
                local UICorner = Instance.new("UICorner")
                local ImgDrop = Instance.new("ImageLabel")
                local DropdownButton = Instance.new("TextButton")
                local Dropdownlisttt = Instance.new("Frame")
                local DropdownScroll = Instance.new("ScrollingFrame")
                local ScrollContainer = Instance.new("Frame")
                local ScrollContainerList = Instance.new("UIListLayout")
                
                DropdownFrame.Name = Title .. "DropdownSectionFrame"
                DropdownFrame.Parent = Section
                DropdownFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                DropdownFrame.BackgroundTransparency = 1.000
                DropdownFrame.Position = UDim2.new(0, 0, 0.473684222, 0)
                DropdownFrame.Size = UDim2.new(1, 0, 0, 25)
                
                Dropdownbg.Name = "Background1"
                Dropdownbg.Parent = DropdownFrame
                Dropdownbg.AnchorPoint = Vector2.new(0.5, 0.5)
                Dropdownbg.Position = UDim2.new(0.5, 0, 0.5, 0)
                Dropdownbg.Size = UDim2.new(1, -10, 1, 0)
                Dropdownbg.ClipsDescendants = true
                Dropdownbg.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
                Dropdownbg.BackgroundTransparency = 0.25
                
                Dropdowncorner.CornerRadius = UDim.new(0, 4)
                Dropdowncorner.Name = "Dropdowncorner"
                Dropdowncorner.Parent = Dropdownbg
                
                Topdrop.Name = "Background2"
                Topdrop.Parent = Dropdownbg
                Topdrop.Size = UDim2.new(1, 0, 0, 25)
                Topdrop.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
                Topdrop.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
                
                UICorner.CornerRadius = UDim.new(0, 4)
                UICorner.Parent = Topdrop
                
                local Dropdowntitle
                if Search then
                    Dropdowntitle = Instance.new("TextBox")
                    Dropdowntitle.PlaceholderText = Title
                    Dropdowntitle.PlaceholderColor3 = getgenv().UIColor["Placeholder Text Color"]
                else
                    Dropdowntitle = Instance.new("TextLabel")
                    Dropdowntitle.Text = Title
                end
                
                Dropdowntitle.Name = "TextColorPlaceholder"
                Dropdowntitle.Parent = Topdrop
                Dropdowntitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                Dropdowntitle.BackgroundTransparency = 1.000
                Dropdowntitle.Position = UDim2.new(0, 10, 0, 0)
                Dropdowntitle.Size = UDim2.new(1, -40, 1, 0)
                Dropdowntitle.Font = Enum.Font.GothamBlack
                Dropdowntitle.TextSize = 14.000
                Dropdowntitle.TextXAlignment = Enum.TextXAlignment.Left
                Dropdowntitle.ClipsDescendants = true
                Dropdowntitle.TextColor3 = getgenv().UIColor["Text Color"]
                
                ImgDrop.Name = "ImgDrop"
                ImgDrop.Parent = Topdrop
                ImgDrop.AnchorPoint = Vector2.new(1, 0.5)
                ImgDrop.BackgroundTransparency = 1.000
                ImgDrop.BorderColor3 = Color3.fromRGB(27, 42, 53)
                ImgDrop.Position = UDim2.new(1, -6, 0.5, 0)
                ImgDrop.Size = UDim2.new(0, 15, 0, 15)
                ImgDrop.Image = "rbxassetid://6954383209"
                ImgDrop.ImageColor3 = getgenv().UIColor["Dropdown Icon Color"]
                
                DropdownButton.Name = "DropdownButton"
                DropdownButton.Parent = Topdrop
                DropdownButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                DropdownButton.BackgroundTransparency = 1.000
                DropdownButton.Size = Search and UDim2.new(0, 30, 0, 30) or UDim2.new(1, 0, 1 , 0)
                DropdownButton.Position = Search and UDim2.new(1, -35, 0, 0) or UDim2.new(0 , 0 , 0 , 0)
                DropdownButton.Font = Enum.Font.GothamBold
                DropdownButton.Text = ""
                DropdownButton.TextColor3 = Color3.fromRGB(230, 230, 230)
                DropdownButton.TextSize = 14.000
                
                Dropdownlisttt.Name = "Dropdownlisttt"
                Dropdownlisttt.Parent = Dropdownbg
                Dropdownlisttt.BackgroundTransparency = 1.000
                Dropdownlisttt.BorderSizePixel = 0
                Dropdownlisttt.Position = UDim2.new(0, 0, 0, 25)
                Dropdownlisttt.Size = UDim2.new(1, 0, 0, 0)
                Dropdownlisttt.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                
                DropdownScroll.Name = "DropdownScroll"
                DropdownScroll.Parent = Dropdownlisttt
                DropdownScroll.Active = true
                DropdownScroll.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                DropdownScroll.BackgroundTransparency = 1.000
                DropdownScroll.BorderSizePixel = 0
                DropdownScroll.Size = UDim2.new(1, 0, 1, 0)
                DropdownScroll.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
                DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
                DropdownScroll.ScrollBarThickness = 5
                DropdownScroll.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
                DropdownScroll.ScrollingEnabled = true
                DropdownScroll.VerticalScrollBarInset = Enum.ScrollBarInset.Always
                
                ScrollContainer.Name = "ScrollContainer"
                ScrollContainer.Parent = DropdownScroll
                ScrollContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                ScrollContainer.BackgroundTransparency = 1.000
                ScrollContainer.Position = UDim2.new(0, 5, 0, 5)
                ScrollContainer.Size = UDim2.new(1, -15, 1, -5)
                
                ScrollContainerList.Name = "ScrollContainerList"
                ScrollContainerList.Parent = ScrollContainer
                ScrollContainerList.SortOrder = Enum.SortOrder.LayoutOrder
                ScrollContainerList.Padding = UDim.new(0, 5)
                
                -- Tạo internal section để chứa các control
                local InternalSection = Instance.new("Frame")
                InternalSection.Name = "InternalSection"
                InternalSection.Parent = ScrollContainer
                InternalSection.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                InternalSection.BackgroundTransparency = 1.000
                InternalSection.Size = UDim2.new(1, 0, 0, 0)
                InternalSection.AutomaticSize = Enum.AutomaticSize.Y
                
                local InternalList = Instance.new("UIListLayout")
                InternalList.Name = "InternalList"
                InternalList.Parent = InternalSection
                InternalList.SortOrder = Enum.SortOrder.LayoutOrder
                InternalList.Padding = UDim.new(0, 5)
                
                local isOpen = false
                
                DropdownButton.MouseButton1Click:Connect(function()
                    isOpen = not isOpen
                    
                    local listsize = isOpen and UDim2.new(1, 0, 0, 200) or UDim2.new(1, 0, 0, 0)
                    local mainsize = isOpen and UDim2.new(1, 0, 0, 230) or UDim2.new(1, 0, 0, 25)
                    local DropCRotation = isOpen and 90 or 0
                    
                    TweenService:Create(Dropdownlisttt, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                        Size = listsize
                    }):Play()
                    TweenService:Create(DropdownFrame, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                        Size = mainsize
                    }):Play()
                    TweenService:Create(ImgDrop, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                        Rotation = DropCRotation
                    }):Play()
                end)
                
                ScrollContainerList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
                    DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 10 + ScrollContainerList.AbsoluteContentSize.Y + 5)
                end)
                
                InternalList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
                    local contentHeight = math.min(InternalList.AbsoluteContentSize.Y + 10, 300)
                    local listsize = isOpen and UDim2.new(1, 0, 0, contentHeight) or UDim2.new(1, 0, 0, 0)
                    local mainsize = isOpen and UDim2.new(1, 0, 0, contentHeight + 25) or UDim2.new(1, 0, 0, 25)
                    
                    if isOpen then
                        TweenService:Create(Dropdownlisttt, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                            Size = listsize
                        }):Play()
                        TweenService:Create(DropdownFrame, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                            Size = mainsize
                        }):Play()
                    end
                end)
                
                -- Tạo dropdown section functions (CHỈ CÓ SLIDER)
                local dropdownSectionFunction = {}
                
                -- HÀM TẠO SLIDER (RỘNG HƠN, SÁT VIỀN)
                function dropdownSectionFunction:AddSlider(Setting)
                    local TitleText = tostring(Setting.Text or Setting.Title) or ""
                    local minValue = tonumber(Setting.Min) or 0
                    local maxValue = tonumber(Setting.Max) or 100
                    local Precise = Setting.Precise or false
                    local DefaultValue = tonumber(Setting.Default) or 0
                    local Callback = Setting.Callback
                    local Rounding = Setting.Rouding or Setting.Rounding
                    
                    local SliderFrame = Instance.new("Frame")
                    local SliderCorner = Instance.new("UICorner")
                    local SliderBG = Instance.new("Frame")
                    local SliderBGCorner = Instance.new("UICorner")
                    local SliderTitle = Instance.new("TextLabel")
                    local SliderBar = Instance.new("Frame")
                    local SliderButton = Instance.new("TextButton")
                    local SliderBarCorner = Instance.new("UICorner")
                    local Bar = Instance.new("Frame")
                    local BarCorner = Instance.new("UICorner")
                    local Sliderboxframe = Instance.new("Frame")
                    local Sliderbox = Instance.new("UICorner")
                    local Sliderbox_2 = Instance.new("TextBox")
                    
                    SliderFrame.Name = TitleText
                    SliderFrame.Parent = InternalSection
                    SliderFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
                    SliderFrame.BackgroundTransparency = 1.000
                    SliderFrame.Size = UDim2.new(1, 0, 0, 50)  -- Chiếm toàn bộ chiều rộng
                    
                    SliderCorner.CornerRadius = UDim.new(0, 4)
                    SliderCorner.Name = "SliderCorner"
                    SliderCorner.Parent = SliderFrame
                    
                    SliderBG.Name = "Background1"
                    SliderBG.Parent = SliderFrame
                    SliderBG.AnchorPoint = Vector2.new(0.5, 0.5)
                    SliderBG.Position = UDim2.new(0.5, 0, 0.5, 0)
                    SliderBG.Size = UDim2.new(1, -5, 1, 0)  -- Chiếm gần toàn bộ (trừ 5 pixel)
                    SliderBG.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
                    SliderBG.BackgroundTransparency = 0.25
                    
                    SliderBGCorner.CornerRadius = UDim.new(0, 4)
                    SliderBGCorner.Name = "SliderBGCorner"
                    SliderBGCorner.Parent = SliderBG
                    
                    SliderTitle.Name = "TextColor"
                    SliderTitle.Parent = SliderBG
                    SliderTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                    SliderTitle.BackgroundTransparency = 1.000
                    SliderTitle.Position = UDim2.new(0, 10, 0, 0)
                    SliderTitle.Size = UDim2.new(0.65, -10, 0, 25)  -- Title chiếm 65%
                    SliderTitle.Font = Enum.Font.GothamBlack
                    SliderTitle.Text = TitleText
                    SliderTitle.TextSize = 14.000
                    SliderTitle.RichText = true
                    SliderTitle.TextXAlignment = Enum.TextXAlignment.Left
                    SliderTitle.TextColor3 = getgenv().UIColor["Text Color"]
                    
                    SliderBar.Name = "SliderBar"
                    SliderBar.Parent = SliderFrame
                    SliderBar.AnchorPoint = Vector2.new(0.5, 0.5)
                    SliderBar.Position = UDim2.new(0.5, 0, 0.5, 14)
                    SliderBar.Size = UDim2.new(0.9, 0, 0, 6)  -- Thanh slider rộng 90%
                    SliderBar.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
                    
                    SliderButton.Name = "SliderButton"
                    SliderButton.Parent = SliderBar
                    SliderButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                    SliderButton.BackgroundTransparency = 1.000
                    SliderButton.Size = UDim2.new(1, 0, 1, 0)
                    SliderButton.Font = Enum.Font.GothamBold
                    SliderButton.Text = ""
                    SliderButton.TextColor3 = Color3.fromRGB(230, 230, 230)
                    SliderButton.TextSize = 14.000
                    
                    SliderBarCorner.CornerRadius = UDim.new(1, 0)
                    SliderBarCorner.Name = "SliderBarCorner"
                    SliderBarCorner.Parent = SliderBar
                    
                    Bar.Name = "Bar"
                    Bar.BorderSizePixel = 0
                    Bar.Parent = SliderBar
                    Bar.Size = UDim2.new(0, 0, 1, 0)
                    Bar.BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
                    
                    BarCorner.CornerRadius = UDim.new(1, 0)
                    BarCorner.Name = "BarCorner"
                    BarCorner.Parent = Bar
                    
                    Sliderboxframe.Name = "Background2"
                    Sliderboxframe.Parent = SliderFrame
                    Sliderboxframe.AnchorPoint = Vector2.new(1, 0)
                    Sliderboxframe.Position = UDim2.new(1, -10, 0, 5)
                    Sliderboxframe.Size = UDim2.new(0.25, 0, 0, 25)  -- Textbox chiếm 25%
                    Sliderboxframe.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
                    
                    Sliderbox.CornerRadius = UDim.new(0, 4)
                    Sliderbox.Name = "Sliderbox"
                    Sliderbox.Parent = Sliderboxframe
                    
                    Sliderbox_2.Name = "TextColor"
                    Sliderbox_2.Parent = Sliderboxframe
                    Sliderbox_2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
                    Sliderbox_2.BackgroundTransparency = 1.000
                    Sliderbox_2.Size = UDim2.new(1, 0, 1, 0)
                    Sliderbox_2.Font = Enum.Font.GothamBold
                    Sliderbox_2.Text = ""
                    Sliderbox_2.TextSize = 14.000
                    Sliderbox_2.TextColor3 = getgenv().UIColor["Text Color"]
                    
                    SliderButton.MouseEnter:Connect(function()
                        TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                            BackgroundColor3 = getgenv().UIColor["Slider Highlight Color"]
                        }):Play()
                    end)
                    
                    SliderButton.MouseLeave:Connect(function()
                        TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
                            BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
                        }):Play()
                    end)
                    
                    local callBackAndSetText = function(val)
                        Sliderbox_2.Text = tostring(val)
                        Callback(tonumber(val))
                    end
                    if DefaultValue then
                        if DefaultValue <= minValue then
                            DefaultValue = minValue
                        elseif DefaultValue >= maxValue then
                            DefaultValue = maxValue
                        end
                        Bar.Size = UDim2.new(1 - ((maxValue - DefaultValue) / (maxValue - minValue)), 0, 0, 6)
                        Sliderbox_2.Text = tostring(DefaultValue)
                    end
                    
                    
                    local dragging = false
                    local dragInput
                    local holdTime = 0
                    local holdStarted = 0
                    
                    local function onInputBegan(input)
                        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                            holdStarted = tick()
                            
                            input.Changed:Connect(function()
                                if input.UserInputState == Enum.UserInputState.End then
                                    dragging = false
                                    holdStarted = 0
                                end
                            end)
                        end
                    end
                    
                    local function onInputEnded(input)
                        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                            dragging = false
                            holdStarted = 0
                        end
                    end
                    
                    local function onInputChanged(input)
                        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                            dragInput = input
                        end
                    end
                    
                    SliderButton.InputBegan:Connect(onInputBegan)
                    SliderButton.InputEnded:Connect(onInputEnded)
                    SliderButton.InputChanged:Connect(onInputChanged)
                    
                    RunService.RenderStepped:Connect(function()
                        if holdStarted > 0 and (tick() - holdStarted >= holdTime) and not dragging then
                            dragging = true
                        end
                        
                        if dragging and dragInput then
                            local barWidth = math.clamp(dragInput.Position.X - Bar.AbsolutePosition.X, 0, SliderBar.AbsoluteSize.X)
                            local percentage = barWidth / SliderBar.AbsoluteSize.X
                            local value = minValue + (maxValue - minValue) * percentage
                            
                            if Rounding then
                                value = tonumber(string.format("%.".. Rounding .."f", value))
                            elseif not Precise then
                                value = math.floor(value)
                            end
                            
                            value = math.clamp(value, minValue, maxValue)
                            
                            pcall(function()
                                callBackAndSetText(value)
                            end)
                            Bar.Size = UDim2.new(percentage, 0, 1, 0)
                        end
                    end)
                    
                    local function GetSliderValue(Value)
                        Value = tonumber(Value) or minValue
                        Value = math.clamp(Value, minValue, maxValue)
                        
                        if Rounding then
                            Value = tonumber(string.format("%.".. Rounding .."f", Value))
                        elseif not Precise then
                            Value = math.floor(Value)
                        end
                        
                        local percentage = (Value - minValue) / (maxValue - minValue)
                        Bar.Size = UDim2.new(percentage, 0, 1, 0)
                        callBackAndSetText(Value)
                    end
                    
                    Sliderbox_2.FocusLost:Connect(function()
                        GetSliderValue(Sliderbox_2.Text)
                    end)
                    
                    local slider_function = {}
                    function slider_function.SetValue(Value)
                        GetSliderValue(Value)
                    end
                    
                    function slider_function.GetValue()
                        return tonumber(Sliderbox_2.Text) or minValue
                    end
                    
                    return slider_function
                end
                
                function dropdownSectionFunction:SetOpen(state)
                    if state ~= isOpen then
                        DropdownButton.MouseButton1Click:Fire()
                    end
                end
                
                function dropdownSectionFunction:GetOpen()
                    return isOpen
                end
                
                function dropdownSectionFunction:SetTitle(newTitle)
                    if Search then
                        Dropdowntitle.PlaceholderText = newTitle
                    else
                        Dropdowntitle.Text = newTitle
                    end
                end
                
                local controlData = {
                    Name = Title,
                    Section = Section,
                    Element = DropdownFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
                return dropdownSectionFunction
            end
            
			function sectionFunction:AddDropdown(idk, Setting)
				local Title = tostring(Setting.Text or Setting.Title) or ""
				local List = Setting.Values
				local Search = Setting.Search or false
				local Selected = Setting.Selected or Setting.Multi or false
				local Slider = Setting.Slider or false
				local SliderRelease = Setting.SliderRelease or false
				local Default = (function ()
                    if Setting.Default then
                        if type(Setting.Default) == "number" then
                            return List[Setting.Default]
                        elseif type(Setting.Default) == "string" then
                            return Setting.Default
                        end
                    end
                    return nil
                end)()
				local Callback = Setting.Callback
				local pairs = Setting.SortPairs or pairs
				local DropdownFrame = Instance.new("Frame")
				local Dropdownbg = Instance.new("Frame")
				local Dropdowncorner = Instance.new("UICorner")
				local Topdrop = Instance.new("Frame")
				local UICorner = Instance.new("UICorner")
				local ImgDrop = Instance.new("ImageLabel")
				local DropdownButton = Instance.new("TextButton")
				local Dropdownlisttt = Instance.new("Frame")
				local DropdownScroll = Instance.new("ScrollingFrame")
				local ScrollContainer = Instance.new("Frame")
				local ScrollContainerList = Instance.new("UIListLayout")
				local dropdownLeave = false
				local Dropdowntitle;
				if Search then
					Dropdowntitle = Instance.new("TextBox")
				else
					Dropdowntitle = Instance.new("TextLabel")
				end
				DropdownFrame.Name = Title .. "DropdownFrame"
				DropdownFrame.Parent = Section
				DropdownFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownFrame.BackgroundTransparency = 1.000
				DropdownFrame.Position = UDim2.new(0, 0, 0.473684222, 0)
				DropdownFrame.Size = UDim2.new(1, 0, 0, 25)
				Dropdownbg.Name = "Background1"
				Dropdownbg.Parent = DropdownFrame
				Dropdownbg.AnchorPoint = Vector2.new(0.5, 0.5)
				Dropdownbg.Position = UDim2.new(0.5, 0, 0.5, 0)
				Dropdownbg.Size = UDim2.new(1, -10, 1, 0)
				Dropdownbg.ClipsDescendants = true
				Dropdownbg.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
				Dropdownbg.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
				Dropdowncorner.CornerRadius = UDim.new(0, 4)
				Dropdowncorner.Name = "Dropdowncorner"
				Dropdowncorner.Parent = Dropdownbg
				Topdrop.Name = "Background2"
				Topdrop.Parent = Dropdownbg
				Topdrop.Size = UDim2.new(1, 0, 0, 25)
				Topdrop.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
				Topdrop.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
				UICorner.CornerRadius = UDim.new(0, 4)
				UICorner.Parent = Topdrop
				Dropdowntitle.Name = "TextColorPlaceholder"
				Dropdowntitle.Parent = Topdrop
				Dropdowntitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Dropdowntitle.BackgroundTransparency = 1.000
				Dropdowntitle.Position = UDim2.new(0, 10, 0, 0)
				Dropdowntitle.Size = UDim2.new(1, -40, 1, 0)
				Dropdowntitle.Font = Enum.Font.GothamBlack
				Dropdowntitle.Text = ''
				Dropdowntitle.TextSize = 14.000
				Dropdowntitle.TextXAlignment = Enum.TextXAlignment.Left
				Dropdowntitle.ClipsDescendants = true
				local Sel = Instance.new("StringValue", Dropdowntitle)
				Sel.Value = ""
				if Default and table.find(List, Default) then
					Sel.Value = Default
				end
				if not Selected then
					if Search then
						Dropdowntitle.PlaceholderColor3 = getgenv().UIColor["Placeholder Text Color"]
						Dropdowntitle.PlaceholderText = Title .. ': ' .. tostring(Default or "");
					else
						Dropdowntitle.Text = Title .. ': ' .. tostring(Default or "");
					end
				else
					if Search then
						Dropdowntitle.PlaceholderColor3 = getgenv().UIColor["Placeholder Text Color"]
						Dropdowntitle.PlaceholderText = Title .. ': ' .. tostring(Default or "");
					else
						Dropdowntitle.Text = Title .. ': ' .. tostring(Default or "");
					end
				end
				Dropdowntitle.TextColor3 = getgenv().UIColor["Text Color"]
				ImgDrop.Name = "ImgDrop"
				ImgDrop.Parent = Topdrop
				ImgDrop.AnchorPoint = Vector2.new(1, 0.5)
				ImgDrop.BackgroundTransparency = 1.000
				ImgDrop.BorderColor3 = Color3.fromRGB(27, 42, 53)
				ImgDrop.Position = UDim2.new(1, -6, 0.5, 0)
				ImgDrop.Size = UDim2.new(0, 15, 0, 15)
				ImgDrop.Image = "rbxassetid://6954383209"
				ImgDrop.ImageColor3 = getgenv().UIColor["Dropdown Icon Color"]
				DropdownButton.Name = "DropdownButton"
				DropdownButton.Parent = Topdrop
				DropdownButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownButton.BackgroundTransparency = 1.000
				DropdownButton.Size = Search and UDim2.new(0, 30, 0, 30) or UDim2.new(1, 0, 1 , 0)
				DropdownButton.Position = Search and UDim2.new(1, -35, 0, 0) or UDim2.new(0 , 0 , 0 , 0)
				DropdownButton.Font = Enum.Font.GothamBold
				DropdownButton.Text = ""
				DropdownButton.TextColor3 = Color3.fromRGB(230, 230, 230)
				DropdownButton.TextSize = 14.000
				Dropdownlisttt.Name = "Dropdownlisttt"
				Dropdownlisttt.Parent = Dropdownbg
				Dropdownlisttt.BackgroundTransparency = 1.000
				Dropdownlisttt.BorderSizePixel = 0
				Dropdownlisttt.Position = UDim2.new(0, 0, 0, 25)
				Dropdownlisttt.Size = UDim2.new(1, 0, 0, 25)
				Dropdownlisttt.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownScroll.Name = "DropdownScroll"
				DropdownScroll.Parent = Dropdownlisttt
				DropdownScroll.Active = true
				DropdownScroll.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownScroll.BackgroundTransparency = 1.000
				DropdownScroll.BorderSizePixel = 0
				DropdownScroll.Size = UDim2.new(1, 0, 1, 0)
				DropdownScroll.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
				DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
				DropdownScroll.ScrollBarThickness = 5
				DropdownScroll.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
				DropdownScroll.ScrollingEnabled = true
				DropdownScroll.VerticalScrollBarInset = Enum.ScrollBarInset.Always
				ScrollContainer.Name = "ScrollContainer"
				ScrollContainer.Parent = DropdownScroll
				ScrollContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ScrollContainer.BackgroundTransparency = 1.000
				ScrollContainer.Position = UDim2.new(0, 5, 0, 5)
				ScrollContainer.Size = UDim2.new(1, -15, 1, -5)
				ScrollContainerList.Name = "ScrollContainerList"
				ScrollContainerList.Parent = ScrollContainer
				ScrollContainerList.SortOrder = Enum.SortOrder.LayoutOrder
				ScrollContainerList.Padding = UDim.new(0, 5)
				ScrollContainerList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
					DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 10 + ScrollContainerList.AbsoluteContentSize.Y + 5)
				end)
				local isbusy = false
				local found = {}
				local searchtable = {}
				local function edit()
					for i in pairs(found) do
						found[i] = nil
					end
					for h, l in pairs(ScrollContainer:GetChildren()) do
						if not l:IsA("UIListLayout") and not l:IsA("UIPadding") and not l:IsA('UIGridLayout') then
							l.Visible = false
						end
					end
					Dropdowntitle.Text = string.lower(Dropdowntitle.Text)
				end
				local function SearchDropdown()
					local Results = {}
					for i, v in pairs(searchtable) do
						if string.find(v, Dropdowntitle.Text) then
							table.insert(found, v)
						end
					end
					for a, b in pairs(ScrollContainer:GetChildren()) do
						for c, d in pairs(found) do
							if d == b.Name then
								b.Visible = true
							end
						end
					end
				end
				local function clear_object_in_list()
					for i, v in next, ScrollContainer:GetChildren() do
						if v:IsA('Frame') then
							v:Destroy()
						end
					end
				end
				local ListNew
                local OrderedList = {} -- Thêm biến lưu thứ tự
                if Selected then
                    ListNew = {}
                    for _, value in ipairs(List) do
                        -- Kiểm tra nếu value trùng với Default thì set true
                        ListNew[value] = (value == Default)
                        table.insert(OrderedList, value) -- Lưu thứ tự
                    end
                else
                    ListNew = List
                end
				local function refreshlist(SortPairs)
					pairs = SortPairs or pairs
					clear_object_in_list()
					searchtable = {}
					for i, v in pairs(ListNew) do
						if Selected then
							table.insert(searchtable, string.lower(i))
						elseif Slider then
							table.insert(searchtable, string.lower(v['Title']))
						else
							table.insert(searchtable, string.lower(v))
						end
					end
					if Selected then
                        for _, i in ipairs(OrderedList) do
                            local v = ListNew[i]
							local SampleItem = Instance.new("Frame")
							local SampleItemCorner = Instance.new("UICorner")
							local SampleItemBG = Instance.new("Frame")
							local SampleItemBGCorner = Instance.new("UICorner")
							local SampleItemTitle = Instance.new("TextLabel")
							local SampleItemCheck = Instance.new("ImageButton")
							local SampleItemButton = Instance.new("TextButton")
							SampleItem.Name = string.lower(i)
							SampleItem.Parent = ScrollContainer
							SampleItem.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
							SampleItem.BackgroundTransparency = 1.000
							SampleItem.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItem.LayoutOrder = 1
							SampleItem.Position = UDim2.new(0, 0, 0.208333328, 0)
							SampleItem.Size = UDim2.new(1, 0, 0, 25)
							SampleItemCorner.CornerRadius = UDim.new(0, 4)
							SampleItemCorner.Name = "SampleItemCorner"
							SampleItemCorner.Parent = SampleItem
							SampleItemBG.Name = "SampleItemBG"
							SampleItemBG.Parent = SampleItem
							SampleItemBG.AnchorPoint = Vector2.new(0.5, 0.5)
							SampleItemBG.BackgroundColor3 = v and UIColor["Dropdown Selected Check Color"] or Color3.fromRGB(255, 255, 255)
							SampleItemBG.BackgroundTransparency = v and .5 or 1
							SampleItemBG.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItemBG.Position = UDim2.new(0.5, 0, 0.5, 0)
							SampleItemBG.Size = UDim2.new(1, 0, 1, 0)
							SampleItemBGCorner.CornerRadius = UDim.new(0, 4)
							SampleItemBGCorner.Name = "SampleItemBGCorner"
							SampleItemBGCorner.Parent = SampleItemBG
							SampleItemTitle.Name = "SampleItemTitle"
							SampleItemTitle.Parent = SampleItemBG
							SampleItemTitle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemTitle.BackgroundTransparency = 1.000
							SampleItemTitle.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItemTitle.Position = UDim2.new(0, 10, 0, 0)
							SampleItemTitle.Size = UDim2.new(1, -40, 0, 25)
							SampleItemTitle.Font = Enum.Font.GothamBlack
							SampleItemTitle.Text = tostring(i)
							SampleItemTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemTitle.TextSize = 14.000
							SampleItemTitle.TextStrokeTransparency = 0.500
							SampleItemTitle.TextXAlignment = Enum.TextXAlignment.Left
							SampleItemCheck.Name = "SampleItemCheck"
							SampleItemCheck.Parent = SampleItemBG
							SampleItemCheck.AnchorPoint = Vector2.new(1, 0.5)
							SampleItemCheck.BackgroundTransparency = 1.000
							SampleItemCheck.Position = UDim2.new(1, 0, 0.5, 0)
							SampleItemCheck.Size = UDim2.new(0, 25, 0, 25)
							SampleItemCheck.ZIndex = 2
							SampleItemCheck.Image = "rbxassetid://3926305904"
							SampleItemCheck.ImageColor3 = UIColor["Dropdown Selected Check Color"]
							SampleItemCheck.ImageRectOffset = Vector2.new(312, 4)
							SampleItemCheck.ImageRectSize = Vector2.new(24, 24)
							SampleItemCheck.ImageTransparency = v and 0 or 1
							SampleItemButton.Name = "SampleItemButton"
							SampleItemButton.Parent = SampleItem
							SampleItemButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemButton.BackgroundTransparency = 1.000
							SampleItemButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
							SampleItemButton.BorderSizePixel = 0
							SampleItemButton.Size = UDim2.new(1, 0, 1, 0)
							SampleItemButton.Font = Enum.Font.SourceSans
							SampleItemButton.TextColor3 = getgenv().UIColor["Text Color"]
							SampleItemButton.TextSize = 14.000
							SampleItemButton.TextTransparency = 1.000
							SampleItemButton.MouseEnter:Connect(function()
								if v then
									return
								end
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								}
										):Play()
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundTransparency = .7
								}
										):Play()
							end)
							SampleItemButton.MouseLeave:Connect(function()
								if v then
									return
								end
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								}
										):Play()
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundTransparency = 1
								}
										):Play()
							end)
							SampleItemButton.MouseButton1Click:Connect(function()
								v = not v
								TweenService:Create(
											SampleItemCheck,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									ImageTransparency = v and 0 or 1
								}
										):Play()
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundColor3 = v and UIColor["Dropdown Selected Check Color"] or Color3.fromRGB(255, 255, 255)
								}
										):Play()
								TweenService:Create(
											SampleItemBG,
											TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
									BackgroundTransparency = v and .5 or 1
								}
										):Play()
								if Callback then
									Callback(i, v)
									ListNew[i] = v
								end
								local selectedText = {}
								for key, isSelected in pairs(ListNew) do
									if isSelected then
										table.insert(selectedText, tostring(key))
									end
								end
								local joinedText = table.concat(selectedText, ", ")
								if Search then
									Dropdowntitle.PlaceholderText = Title .. ': ' .. joinedText
								else
									Dropdowntitle.Text = Title .. ': ' .. joinedText
								end
							end)
						end
					elseif Slider then
						for i, v in pairs(ListNew) do
							local TitleText = tostring(v.Title) or ""
							local minValue = tonumber(v.Min) or 0
							local maxValue = tonumber(v.Max) or 100
							local Precise = v.Precise or false
							local DefaultValue = tonumber(v.Default) or minValue
							local SizeChia = 365;
							local SliderFrame = Instance.new("Frame")
							local SliderCorner = Instance.new("UICorner")
							local SliderBG = Instance.new("Frame")
							local SliderBGCorner = Instance.new("UICorner")
							local SliderTitle = Instance.new("TextLabel")
							local SliderBar = Instance.new("Frame")
							local SliderButton = Instance.new("TextButton")
							local SliderBarCorner = Instance.new("UICorner")
							local Bar = Instance.new("Frame")
							local BarCorner = Instance.new("UICorner")
							local Sliderboxframe = Instance.new("Frame")
							local Sliderbox = Instance.new("UICorner")
							local Sliderbox_2 = Instance.new("TextBox")
							SliderFrame.Name = string.lower(v['Title'])
							SliderFrame.Parent = ScrollContainer
							SliderFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
							SliderFrame.BackgroundTransparency = 1.000
							SliderFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
							SliderFrame.Size = UDim2.new(1, 0, 0, 50)
							SliderCorner.CornerRadius = UDim.new(0, 4)
							SliderCorner.Name = "SliderCorner"
							SliderCorner.Parent = SliderFrame
							SliderBG.Name = "Background1"
							SliderBG.Parent = SliderFrame
							SliderBG.AnchorPoint = Vector2.new(0.5, 0.5)
							SliderBG.Position = UDim2.new(0.5, 0, 0.5, 0)
							SliderBG.Size = UDim2.new(1, -10, 1, 0)
							SliderBG.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
							SliderBG.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
							SliderBGCorner.CornerRadius = UDim.new(0, 4)
							SliderBGCorner.Name = "SliderBGCorner"
							SliderBGCorner.Parent = SliderBG
							SliderTitle.Name = "TextColor"
							SliderTitle.Parent = SliderBG
							SliderTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							SliderTitle.BackgroundTransparency = 1.000
							SliderTitle.Position = UDim2.new(0, 10, 0, 0)
							SliderTitle.Size = UDim2.new(1, -10, 0, 25)
							SliderTitle.Font = Enum.Font.GothamBlack
							SliderTitle.Text = TitleText
							SliderTitle.TextSize = 14.000
							SliderTitle.TextXAlignment = Enum.TextXAlignment.Left
							SliderTitle.TextColor3 = getgenv().UIColor["Text Color"]
							SliderBar.Name = "SliderBar"
							SliderBar.Parent = SliderFrame
							SliderBar.AnchorPoint = Vector2.new(.5, 0.5)
							SliderBar.Position = UDim2.new(.5, 0, 0.5, 14)
							SliderBar.Size = UDim2.new(1, -20, 0, 6)
							SliderBar.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
							SliderButton.Name = "SliderButton "
							SliderButton.Parent = SliderBar
							SliderButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							SliderButton.BackgroundTransparency = 1.000
							SliderButton.Size = UDim2.new(1, 0, 1, 0)
							SliderButton.Font = Enum.Font.GothamBold
							SliderButton.Text = ""
							SliderButton.TextColor3 = Color3.fromRGB(230, 230, 230)
							SliderButton.TextSize = 14.000
							SliderBarCorner.CornerRadius = UDim.new(1, 0)
							SliderBarCorner.Name = "SliderBarCorner"
							SliderBarCorner.Parent = SliderBar
							Bar.Name = "Bar"
							Bar.BorderSizePixel = 0
							Bar.Parent = SliderBar
							Bar.Size = UDim2.new(0, 0, 1, 0)
							Bar.BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
							BarCorner.CornerRadius = UDim.new(1, 0)
							BarCorner.Name = "BarCorner"
							BarCorner.Parent = Bar
							Sliderboxframe.Name = "Background2"
							Sliderboxframe.Parent = SliderFrame
							Sliderboxframe.AnchorPoint = Vector2.new(1, 0)
							Sliderboxframe.Position = UDim2.new(1, -10, 0, 5)
							Sliderboxframe.Size = UDim2.new(0, 150, 0, 25)
							Sliderboxframe.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
							Sliderbox.CornerRadius = UDim.new(0, 4)
							Sliderbox.Name = "Sliderbox"
							Sliderbox.Parent = Sliderboxframe
							Sliderbox_2.Name = "TextColor"
							Sliderbox_2.Parent = Sliderboxframe
							Sliderbox_2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							Sliderbox_2.BackgroundTransparency = 1.000
							Sliderbox_2.Size = UDim2.new(1, 0, 1, 0)
							Sliderbox_2.Font = Enum.Font.GothamBold
							Sliderbox_2.Text = ""
							Sliderbox_2.TextSize = 14.000
							Sliderbox_2.TextColor3 = getgenv().UIColor["Text Color"]
							SliderButton.MouseEnter:Connect(function()
								TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
									BackgroundColor3 = getgenv().UIColor["Slider Highlight Color"]
								}):Play()
							end)
							SliderButton.MouseLeave:Connect(function()
								TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
									BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
								}):Play()
							end)
							local callBackAndSetText = function(val)
								Sliderbox_2.Text = val
								ListNew[i].Default = val
								Callback(i, v)
							end
							if DefaultValue then
								if DefaultValue <= minValue then
									DefaultValue = minValue
								elseif DefaultValue >= maxValue then
									DefaultValue = maxValue
								end
								Bar.Size = UDim2.new(1 - ((maxValue - DefaultValue) / (maxValue - minValue)), 0, 0, 6)
								callBackAndSetText(DefaultValue)
							end
							if SliderRelease then
								local dragging = false
								local dragInput
								local holdTime = 0
								local holdStarted = 0

										-- Function to detect the start of dragging (for both mouse and touch)
								local function onInputBegan(input)
									if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
										holdStarted = tick() -- Record the time when holding starts
										
												-- Listen for release to stop dragging
										input.Changed:Connect(function()
											if input.UserInputState == Enum.UserInputState.End then
												dragging = false
												holdStarted = 0 -- Reset the hold timer
											end
										end)
									end
								end
										
										-- Function to detect when dragging stops
								local function onInputEnded(input)
									if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
										dragging = false
										holdStarted = 0 -- Reset the hold timer
									end
								end

										-- Detect input movement (for both mouse and touch)
								local function onInputChanged(input)
									if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
										dragInput = input
									end
								end
										
										-- Connect the events
								SliderButton.InputBegan:Connect(onInputBegan)
								SliderButton.InputEnded:Connect(onInputEnded)
								SliderButton.InputChanged:Connect(onInputChanged)
										
										-- RenderStepped updates the position while dragging
								RunService.RenderStepped:Connect(function()
									if holdStarted > 0 and (tick() - holdStarted >= holdTime) and not dragging then
										dragging = true
									end
									if dragging and dragInput then
										local value = Precise and  tonumber(string.format("%.1f", (((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))) or math.floor((((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))
										pcall(function()
											callBackAndSetText(value)
										end)
										Bar.Size = UDim2.new(0, math.clamp(dragInput.Position.X - Bar.AbsolutePosition.X, 0, SizeChia), 0, 6)
									end
								end)
							else
								local dragging = false
								local dragInput
								local holdTime = 0 -- Time to hold before dragging is enabled
								local holdStarted = 0

										-- Function to detect the start of dragging (for both mouse and touch)
								local function onInputBegan(input)
									if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
										holdStarted = tick() -- Record the time when holding starts
										
												-- Listen for release to stop dragging
										input.Changed:Connect(function()
											if input.UserInputState == Enum.UserInputState.End then
												dragging = false
												holdStarted = 0 -- Reset the hold timer
											end
										end)
									end
								end
										
										-- Function to detect when dragging stops
								local function onInputEnded(input)
									if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
										dragging = false
										holdStarted = 0 -- Reset the hold timer
									end
								end

										-- Detect input movement (for both mouse and touch)
								local function onInputChanged(input)
									if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
										dragInput = input
									end
								end
										
										-- Connect the events
								SliderButton.InputBegan:Connect(onInputBegan)
								SliderButton.InputEnded:Connect(onInputEnded)
								SliderButton.InputChanged:Connect(onInputChanged)
										
										-- RenderStepped updates the position while dragging
								RunService.RenderStepped:Connect(function()
									if holdStarted > 0 and (tick() - holdStarted >= holdTime) and not dragging then
										dragging = true
									end
									if dragging and dragInput then
										local value = Precise and  tonumber(string.format("%.1f", (((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))) or math.floor((((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))
										pcall(function()
											callBackAndSetText(value)
										end)
										Bar.Size = UDim2.new(0, math.clamp(dragInput.Position.X - Bar.AbsolutePosition.X, 0, SizeChia), 0, 6)
									end
								end)
							end
							local function GetSliderValue(Value)
								if tonumber(Value) <= minValue then
									Bar.Size = UDim2.new(0, (0 * SizeChia), 0, 6)
									callBackAndSetText(minValue)
								elseif tonumber(Value) >= maxValue then
									Bar.Size = UDim2.new(0, (maxValue  /  maxValue * SizeChia), 0, 6)
									callBackAndSetText(maxValue)
								else
									Bar.Size = UDim2.new(1 - ((maxValue - Value) / (maxValue - minValue)), 0, 0, 6)
									callBackAndSetText(Value)
								end
							end
							Sliderbox_2.FocusLost:Connect(function()
								GetSliderValue(Sliderbox_2.Text)
							end)
						end
					else
						for i, v in pairs (ListNew) do
							if typeof(v) == "string" then
								local SampleItem = Instance.new("Frame")
								local SampleItemCorner = Instance.new("UICorner")
								local SampleItemBG = Instance.new("Frame")
								local SampleItemBGCorner = Instance.new("UICorner")
								local SampleItemTitle = Instance.new("TextLabel")
								local SampleItemCheck = Instance.new("ImageButton")
								local SampleItemButton = Instance.new("TextButton")
								SampleItem.Name = string.lower(v)
								SampleItem.Parent = ScrollContainer
								SampleItem.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
								SampleItem.BackgroundTransparency = 1.000
								SampleItem.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItem.LayoutOrder = 1
								SampleItem.Position = UDim2.new(0, 0, 0.208333328, 0)
								SampleItem.Size = UDim2.new(1, 0, 0, 25)
								SampleItemCorner.CornerRadius = UDim.new(0, 4)
								SampleItemCorner.Name = "SampleItemCorner"
								SampleItemCorner.Parent = SampleItem
								SampleItemBG.Name = "SampleItemBG"
								SampleItemBG.Parent = SampleItem
								SampleItemBG.AnchorPoint = Vector2.new(0.5, 0.5)
								SampleItemBG.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemBG.BackgroundTransparency = 1
								SampleItemBG.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItemBG.Position = UDim2.new(0.5, 0, 0.5, 0)
								SampleItemBG.Size = UDim2.new(1, 0, 1, 0)
								SampleItemBGCorner.CornerRadius = UDim.new(0, 4)
								SampleItemBGCorner.Name = "SampleItemBGCorner"
								SampleItemBGCorner.Parent = SampleItemBG
								SampleItemTitle.Name = "SampleItemTitle"
								SampleItemTitle.Parent = SampleItemBG
								SampleItemTitle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemTitle.BackgroundTransparency = 1.000
								SampleItemTitle.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItemTitle.Position = UDim2.new(0, 10, 0, 0)
								SampleItemTitle.Size = UDim2.new(1, -40, 0, 25)
								SampleItemTitle.Font = Enum.Font.GothamBlack
								SampleItemTitle.Text = v
								SampleItemTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemTitle.TextSize = 14.000
								SampleItemTitle.TextStrokeTransparency = 0.500
								SampleItemTitle.TextXAlignment = Enum.TextXAlignment.Left
								SampleItemCheck.Name = "SampleItemCheck"
								SampleItemCheck.Parent = SampleItemBG
								SampleItemCheck.AnchorPoint = Vector2.new(1, 0.5)
								SampleItemCheck.BackgroundTransparency = 1.000
								SampleItemCheck.Position = UDim2.new(1, 0, 0.5, 0)
								SampleItemCheck.Size = UDim2.new(0, 25, 0, 25)
								SampleItemCheck.ZIndex = 2
								SampleItemCheck.Image = "rbxassetid://3926305904"
								SampleItemCheck.ImageColor3 = UIColor["Dropdown Selected Check Color"]
								SampleItemCheck.ImageRectOffset = Vector2.new(312, 4)
								SampleItemCheck.ImageRectSize = Vector2.new(24, 24)
								SampleItemCheck.ImageTransparency = 1
								SampleItemButton.Name = "SampleItemButton"
								SampleItemButton.Parent = SampleItem
								SampleItemButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemButton.BackgroundTransparency = 1.000
								SampleItemButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
								SampleItemButton.BorderSizePixel = 0
								SampleItemButton.Size = UDim2.new(1, 0, 1, 0)
								SampleItemButton.Font = Enum.Font.SourceSans
								SampleItemButton.TextColor3 = getgenv().UIColor["Text Color"]
								SampleItemButton.TextSize = 14.000
								SampleItemButton.TextTransparency = 1.000
								SampleItemButton.MouseEnter:Connect(function()
									if Sel.Value == v then
										return
									end
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundColor3 = Color3.fromRGB(255, 255, 255)
									}
											):Play()
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundTransparency = .7
									}
											):Play()
								end)
								SampleItemButton.MouseLeave:Connect(function()
									if Sel.Value == v then
										return
									end
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundColor3 = Color3.fromRGB(255, 255, 255)
									}
											):Play()
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundTransparency = 1
									}
											):Play()
								end)
								SampleItemButton.MouseButton1Click:Connect(function()
									if Search then
										Dropdowntitle.PlaceholderText = Title .. ': ' .. v or ""
										Sel.Value = v
									else
										Dropdowntitle.Text = Title .. ': ' .. v or ""
										Sel.Value = v
									end
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundColor3 = UIColor["Dropdown Selected Check Color"]
									}
											):Play()
									TweenService:Create(
												SampleItemBG,
												TweenInfo.new(getgenv().UIColor["Tween Animation 1 Speed"]), {
										BackgroundTransparency = .5
									}
											):Play()
									if Callback then
										Callback(v)
									end
									if Search then
										Dropdowntitle.Text = ""
									end
									refreshlist()
								end)
								if Sel.Value == v then
									SampleItemBG.BackgroundTransparency = .5;
									SampleItemBG.BackgroundColor3 = UIColor["Dropdown Selected Check Color"]
									SampleItem.LayoutOrder = 0
								end
							end
						end
					end
				end
				if Search then
					Dropdowntitle.Changed:Connect(function()
						edit()
						SearchDropdown()
					end)
				end
				if typeof(Default) ~= 'table' then
					if Search then
						Dropdowntitle.PlaceholderText = Title .. ': ' .. tostring(Default or "")
					else
						Dropdowntitle.Text = Title .. ': ' .. tostring(Default or "")
					end
				elseif Slider then
					Dropdowntitle.Text = ''
					Dropdowntitle.PlaceholderText = Title .. ': '
				elseif Selected then
					if Search then
						Dropdowntitle.PlaceholderText = Title .. ': '
					else
						Dropdowntitle.Text = Title .. ': '
					end
				end
				DropdownButton.MouseButton1Click:Connect(function()
					refreshlist()
					isbusy = not isbusy
					local listsize = isbusy and UDim2.new(1, 0, 0, 170) or UDim2.new(1, 0, 0, 0)
					local mainsize = isbusy and UDim2.new(1, 0, 0, 200) or UDim2.new(1, 0, 0, 25)
					local DropCRotation = isbusy and 90 or 0
					TweenService:Create(Dropdownlisttt, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Size = listsize
					}):Play()
					TweenService:Create(DropdownFrame, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Size = mainsize
					}):Play()
					TweenService:Create(ImgDrop, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Rotation = DropCRotation
					}):Play()
				end)
				local dropdownFunction = {
					rf = refreshlist
				}
				function dropdownFunction:ClearText(v)
					if not Selected then
						if Search then
							Dropdowntitle.PlaceholderText = Title .. ': ' .. (v or "")
						else
							Dropdowntitle.Text = Title .. ': ' .. (v or "")
						end
					else
						Dropdowntitle.Text = Title .. ': ' .. (v or "")
					end
				end
				function dropdownFunction:GetNewList(List)
					Sel.Value = ""
							--refreshlist()
					isbusy = false
					local listsize = isbusy and UDim2.new(1, 0, 0, 170) or UDim2.new(1, 0, 0, 0)
					local mainsize = isbusy and UDim2.new(1, 0, 0, 200) or UDim2.new(1, 0, 0, 25)
					local DropCRotation = isbusy and 90 or 0
					TweenService:Create(Dropdownlisttt, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Size = listsize
					}):Play()
					TweenService:Create(DropdownFrame, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Size = mainsize
					}):Play()
					TweenService:Create(ImgDrop, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						Rotation = DropCRotation
					}):Play()
					ListNew = {}
					ListNew = List
					refreshlist()
					if Search then
						Dropdowntitle.PlaceholderText = Title .. ': '
					else
						Dropdowntitle.Text = Title .. ': '
					end
				end
				-- THÊM ĐOẠN NÀY
                function dropdownFunction:SetValue(value)
                    if not Selected then
                        -- Dropdown đơn lẻ (single)
                        if table.find(ListNew, value) then
                            Sel.Value = value
                            if Search then
                                Dropdowntitle.PlaceholderText = Title .. ': ' .. value
                            else
                                Dropdowntitle.Text = Title .. ': ' .. value
                            end
                            if Callback then
                                Callback(value)
                            end
                            refreshlist()
                        end
                    else
                        -- Dropdown multi-select
                        if ListNew[value] ~= nil then
                            ListNew[value] = true
                            if Search then
                                Dropdowntitle.PlaceholderText = Title .. ': '
                            else
                                Dropdowntitle.Text = Title .. ': '
                            end
                            if Callback then
                                Callback(value, true)
                            end
                            refreshlist()
                        end
                    end
                end
                
                function dropdownFunction:GetValue()
                    if not Selected then
                        return Sel.Value
                    else
                        local result = {}
                        for key, val in pairs(ListNew) do
                            if val == true then
                                table.insert(result, key)
                            end
                        end
                        return result
                    end
                end
				local controlData = {
                    Name = Title,
                    Section = Section,
                    Element = DropdownFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName,
                    SetValue = dropdownFunction.SetValue,  -- THÊM DÒNG NÀY
                    GetValue = dropdownFunction.GetValue   -- THÊM DÒNG NÀY
                }
                table.insert(getgenv().AllControls, controlData)
                
                if Default and Callback then
                    pcall(Callback, Default)
                end
                
                return dropdownFunction
			end

function sectionFunction:AddKeyBind(Setting, Callback)
    local TitleText = tostring(Setting.Title or Setting.Text) or ""
    local Default = Setting.Default or Setting.Key or "F"
    local Mode = Setting.Mode or "Toggle" -- Hold hoặc Toggle
    local Callback = Setting.Callback or Callback or function() end
    
    local function GetKeyString(key)
        local keyStr = tostring(key)
        keyStr = keyStr:gsub("Enum.UserInputType.", "")
        keyStr = keyStr:gsub("Enum.KeyCode.", "")
        return keyStr
    end
    
    local CurrentKey = GetKeyString(Default)
    local CurrentMode = Mode
    local Picking = false
    local ToggleState = false
    local HoldActive = false
    
    -- UI Elements (BỎ ModeButton)
    local BindFrame = Instance.new("Frame")
    local BindCorner = Instance.new("UICorner")
    local BindBG = Instance.new("Frame")
    local ButtonCorner = Instance.new("UICorner")
    local BindButtonTitle = Instance.new("TextLabel")
    local BindCor = Instance.new("Frame")
    local ButtonCorner_2 = Instance.new("UICorner")
    local Bindkey = Instance.new("TextButton")
    
    BindFrame.Name = TitleText .. "bguvl"
    BindFrame.Parent = Section
    BindFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    BindFrame.BackgroundTransparency = 1.000
    BindFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
    BindFrame.Size = UDim2.new(1, 0, 0, 35)
    
    BindCorner.CornerRadius = UDim.new(0, 4)
    BindCorner.Name = "BindCorner"
    BindCorner.Parent = BindFrame
    
    BindBG.Name = "Background1"
    BindBG.Parent = BindFrame
    BindBG.AnchorPoint = Vector2.new(0.5, 0.5)
    BindBG.Position = UDim2.new(0.5, 0, 0.5, 0)
    BindBG.Size = UDim2.new(1, -10, 1, 0)
    BindBG.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
    BindBG.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
    
    ButtonCorner.CornerRadius = UDim.new(0, 4)
    ButtonCorner.Name = "ButtonCorner"
    ButtonCorner.Parent = BindBG
    
    BindButtonTitle.Name = "TextColor"
    BindButtonTitle.Parent = BindBG
    BindButtonTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
    BindButtonTitle.BackgroundTransparency = 1.000
    BindButtonTitle.Position = UDim2.new(0, 10, 0, 0)
    BindButtonTitle.Size = UDim2.new(1, -10, 1, 0)
    BindButtonTitle.Font = Enum.Font.GothamBlack
    BindButtonTitle.Text = TitleText
    BindButtonTitle.TextSize = 14.000
    BindButtonTitle.TextXAlignment = Enum.TextXAlignment.Left
    BindButtonTitle.TextColor3 = getgenv().UIColor["Text Color"]
    
    BindCor.Name = "Background2"
    BindCor.Parent = BindBG
    BindCor.AnchorPoint = Vector2.new(1, 0.5)
    BindCor.Position = UDim2.new(1, -5, 0.5, 0)
    BindCor.Size = UDim2.new(0, 150, 0, 25)
    BindCor.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
    
    ButtonCorner_2.CornerRadius = UDim.new(0, 4)
    ButtonCorner_2.Name = "ButtonCorner"
    ButtonCorner_2.Parent = BindCor
    
    Bindkey.Name = "Bindkey"
    Bindkey.Parent = BindCor
    Bindkey.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
    Bindkey.BackgroundTransparency = 1.000
    Bindkey.Size = UDim2.new(1, 0, 1, 0)
    Bindkey.Font = Enum.Font.GothamBold
    Bindkey.Text = CurrentKey
    Bindkey.TextSize = 14.000
    Bindkey.TextColor3 = getgenv().UIColor["Text Color"]
    
    -- Change Key
    Bindkey.MouseButton1Click:Connect(function()
        if Picking then return end
        
        Picking = true
        Bindkey.Text = "..."
        
        task.wait(0.2)
        
        local Connection
        Connection = uis.InputBegan:Connect(function(input)
            if Picking then
                local Key
                
                if input.UserInputType == Enum.UserInputType.Keyboard then
                    Key = input.KeyCode.Name
                elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
                    Key = "MouseLeft"
                elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
                    Key = "MouseRight"
                end
                
                if Key then
                    Picking = false
                    CurrentKey = Key
                    Bindkey.Text = Key
                    Connection:Disconnect()
                end
            end
        end)
    end)
    
    -- Input Began (Press)
    uis.InputBegan:Connect(function(input, gpe)
        if gpe or Picking then return end
        if uis:GetFocusedTextBox() then return end
        
        local pressedKey
        if input.UserInputType == Enum.UserInputType.Keyboard then
            pressedKey = input.KeyCode.Name
        elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
            pressedKey = "MouseLeft"
        elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
            pressedKey = "MouseRight"
        end
        
        if pressedKey == CurrentKey then
            if CurrentMode == "Toggle" then
                ToggleState = not ToggleState
                pcall(Callback, ToggleState)
            elseif CurrentMode == "Hold" then
                HoldActive = true
                pcall(Callback, true)
            end
        end
    end)
    
    -- Input Ended (Release) - Only for Hold mode
    uis.InputEnded:Connect(function(input)
        if Picking then return end
        if uis:GetFocusedTextBox() then return end
        
        local releasedKey
        if input.UserInputType == Enum.UserInputType.Keyboard then
            releasedKey = input.KeyCode.Name
        elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
            releasedKey = "MouseLeft"
        elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
            releasedKey = "MouseRight"
        end
        
        if releasedKey == CurrentKey and CurrentMode == "Hold" and HoldActive then
            HoldActive = false
            pcall(Callback, false)
        end
    end)
    
    local controlData = {
        Name = TitleText,
        Section = Section,
        Element = BindFrame,
        SectionName = Section_Name,
        TabName = Page_Name,
        TabButton = PageName
    }
    table.insert(getgenv().AllControls, controlData)
    
    local keybindFunction = {}
    
    function keybindFunction:Set(newKey)
        CurrentKey = GetKeyString(newKey)
        Bindkey.Text = CurrentKey
    end
    
    function keybindFunction:Get()
        return CurrentKey
    end
    
    function keybindFunction:SetMode(mode)
        if mode == "Hold" or mode == "Toggle" then
            CurrentMode = mode
            ToggleState = false
            HoldActive = false
        end
    end
    
    function keybindFunction:GetMode()
        return CurrentMode
    end
    
    function keybindFunction:GetState()
        if CurrentMode == "Toggle" then
            return ToggleState
        elseif CurrentMode == "Hold" then
            return HoldActive
        end
        return false
    end
    
    if Callback and Default then
        pcall(Callback, Default)
    end
    
    return keybindFunction
end
			function sectionFunction:AddInput(idk, Setting)
				local TitleText = tostring(Setting.Text or Setting.Title) or ""
				local Placeholder = tostring(Setting.Placeholder) or ""
				local Default = Setting.Default or false
				local Number_Only = Setting.Numeric or false
				local Callback = Setting.Callback
				local BoxFrame = Instance.new("Frame")
				local BoxCorner = Instance.new("UICorner")
				local BoxBG = Instance.new("Frame")
				local ButtonCorner = Instance.new("UICorner")
				local Boxtitle = Instance.new("TextLabel")
				local BoxCor = Instance.new("Frame")
				local ButtonCorner_2 = Instance.new("UICorner")
				local Boxxx = Instance.new("TextBox")
				local Lineeeee = Instance.new("Frame")
				local UICorner = Instance.new("UICorner")
				BoxFrame.Name = "BoxFrame"
				BoxFrame.Parent = Section
				BoxFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
				BoxFrame.BackgroundTransparency = 1.000
				BoxFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
				BoxFrame.Size = UDim2.new(1, 0, 0, 60)
				BoxCorner.CornerRadius = UDim.new(0, 4)
				BoxCorner.Name = "BoxCorner"
				BoxCorner.Parent = BoxFrame
				BoxBG.Name = "Background1"
				BoxBG.Parent = BoxFrame
				BoxBG.AnchorPoint = Vector2.new(0.5, 0.5)
				BoxBG.Position = UDim2.new(0.5, 0, 0.5, 0)
				BoxBG.Size = UDim2.new(1, -10, 1, 0)
				BoxBG.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
				BoxBG.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
				ButtonCorner.CornerRadius = UDim.new(0, 4)
				ButtonCorner.Name = "ButtonCorner"
				ButtonCorner.Parent = BoxBG
				Boxtitle.Name = "TextColor"
				Boxtitle.Parent = BoxBG
				Boxtitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Boxtitle.BackgroundTransparency = 1.000
				Boxtitle.Position = UDim2.new(0, 10, 0, 0)
				Boxtitle.Size = UDim2.new(1, -10, 0.5, 0)
				Boxtitle.Font = Enum.Font.GothamBlack
				Boxtitle.Text = TitleText
				Boxtitle.TextSize = 14.000
				Boxtitle.TextXAlignment = Enum.TextXAlignment.Left
				Boxtitle.TextColor3 = getgenv().UIColor["Text Color"]
				BoxCor.Name = "Background2"
				BoxCor.Parent = BoxBG
				BoxCor.AnchorPoint = Vector2.new(1, 0.5)
				BoxCor.ClipsDescendants = true
				BoxCor.Position = UDim2.new(1, -5, 0, 40)
				BoxCor.Size = UDim2.new(1, -10, 0, 25)
				BoxCor.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
				ButtonCorner_2.CornerRadius = UDim.new(0, 4)
				ButtonCorner_2.Name = "ButtonCorner"
				ButtonCorner_2.Parent = BoxCor
				Boxxx.Name = "TextColorPlaceholder"
				Boxxx.Parent = BoxCor
				Boxxx.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Boxxx.BackgroundTransparency = 1.000
				Boxxx.Position = UDim2.new(0, 5, 0, 0)
				Boxxx.Size = UDim2.new(1, -5, 1, 0)
				Boxxx.Font = Enum.Font.GothamBold
				Boxxx.PlaceholderText = Placeholder
				Boxxx.Text = ""
				Boxxx.TextSize = 14.000
				Boxxx.TextXAlignment = Enum.TextXAlignment.Left
				Boxxx.PlaceholderColor3 = getgenv().UIColor["Placeholder Text Color"]
				Boxxx.TextColor3 = getgenv().UIColor["Text Color"]
				Lineeeee.Name = "TextNSBoxLineeeee"
				Lineeeee.Parent = BoxCor
				Lineeeee.BackgroundTransparency = 1.000
				Lineeeee.Position = UDim2.new(0, 0, 1, -2)
				Lineeeee.Size = UDim2.new(1, 0, 0, 6)
				Lineeeee.BackgroundColor3 = getgenv().UIColor["Box Highlight Color"]
				UICorner.CornerRadius = UDim.new(1, 0)
				UICorner.Parent = Lineeeee
				Boxxx.Focused:Connect(function()
					TweenService:Create(Lineeeee, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						BackgroundTransparency = 0
					}):Play()
				end)
				if Number_Only then
					Boxxx:GetPropertyChangedSignal("Text"):Connect(function()
						if tonumber(Boxxx.Text) then
						else
							Boxxx.PlaceholderText = Placeholder
							Boxxx.Text = ''
						end
					end)
				end
				Boxxx.FocusLost:Connect(function()
					TweenService:Create(Lineeeee, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						BackgroundTransparency = 1
					}):Play()
					if Boxxx.Text ~= '' then
						Callback(Boxxx.Text)
					end
				end)
				local textbox_function = {}
				if Default then
					Boxxx.Text = Default
				end
				function textbox_function.SetValue(Value)
					Boxxx.Text = Value
					Callback(Value)
				end
				local controlData = {
                    Name = TitleText,
                    Section = Section,
                    Element = BoxFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
                if Callback and Default then
                    pcall(Callback, Default)
                end
                
				return textbox_function;
			end
			function sectionFunction:AddSlider(Setting)
				local TitleText = tostring(Setting.Text or Setting.Title) or ""
				local minValue = tonumber(Setting.Min) or 0
				local maxValue = tonumber(Setting.Max) or 100
				local Precise = Setting.Precise or false
				local DefaultValue = tonumber(Setting.Default) or 0
				local Callback = Setting.Callback
				local SizeChia = 400;
				local SliderFrame = Instance.new("Frame")
				local SliderCorner = Instance.new("UICorner")
				local SliderBG = Instance.new("Frame")
				local SliderBGCorner = Instance.new("UICorner")
				local SliderTitle = Instance.new("TextLabel")
				local SliderBar = Instance.new("Frame")
				local SliderButton = Instance.new("TextButton")
				local SliderBarCorner = Instance.new("UICorner")
				local Bar = Instance.new("Frame")
				local BarCorner = Instance.new("UICorner")
				local Sliderboxframe = Instance.new("Frame")
				local Sliderbox = Instance.new("UICorner")
				local Sliderbox_2 = Instance.new("TextBox")
				SliderFrame.Name = TitleText .. 'buda'
				SliderFrame.Parent = Section
				SliderFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
				SliderFrame.BackgroundTransparency = 1.000
				SliderFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
				SliderFrame.Size = UDim2.new(1, 0, 0, 50)
				SliderCorner.CornerRadius = UDim.new(0, 4)
				SliderCorner.Name = "SliderCorner"
				SliderCorner.Parent = SliderFrame
				SliderBG.Name = "Background1"
				SliderBG.Parent = SliderFrame
				SliderBG.AnchorPoint = Vector2.new(0.5, 0.5)
				SliderBG.Position = UDim2.new(0.5, 0, 0.5, 0)
				SliderBG.Size = UDim2.new(1, -10, 1, 0)
				SliderBG.BackgroundColor3 = getgenv().UIColor["Background 1 Color"]
				SliderBG.BackgroundTransparency = getgenv().UIColor["Background 1 Transparency"]
				SliderBGCorner.CornerRadius = UDim.new(0, 4)
				SliderBGCorner.Name = "SliderBGCorner"
				SliderBGCorner.Parent = SliderBG
				SliderTitle.Name = "TextColor"
				SliderTitle.Parent = SliderBG
				SliderTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				SliderTitle.BackgroundTransparency = 1.000
				SliderTitle.Position = UDim2.new(0, 10, 0, 0)
				SliderTitle.Size = UDim2.new(1, -10, 0, 25)
				SliderTitle.Font = Enum.Font.GothamBlack
				SliderTitle.Text = TitleText
				SliderTitle.TextSize = 14.000
				SliderTitle.RichText = true
				SliderTitle.TextXAlignment = Enum.TextXAlignment.Left
				SliderTitle.TextColor3 = getgenv().UIColor["Text Color"]
				SliderBar.Name = "SliderBar"
				SliderBar.Parent = SliderFrame
				SliderBar.AnchorPoint = Vector2.new(.5, 0.5)
				SliderBar.Position = UDim2.new(.5, 0, 0.5, 14)
				SliderBar.Size = UDim2.new(0, 400, 0, 6)
				SliderBar.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
				SliderButton.Name = "SliderButton "
				SliderButton.Parent = SliderBar
				SliderButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				SliderButton.BackgroundTransparency = 1.000
				SliderButton.Size = UDim2.new(1, 0, 1, 0)
				SliderButton.Font = Enum.Font.GothamBold
				SliderButton.Text = ""
				SliderButton.TextColor3 = Color3.fromRGB(230, 230, 230)
				SliderButton.TextSize = 14.000
				SliderBarCorner.CornerRadius = UDim.new(1, 0)
				SliderBarCorner.Name = "SliderBarCorner"
				SliderBarCorner.Parent = SliderBar
				Bar.Name = "Bar"
				Bar.BorderSizePixel = 0
				Bar.Parent = SliderBar
				Bar.Size = UDim2.new(0, 0, 1, 0)
				Bar.BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
				BarCorner.CornerRadius = UDim.new(1, 0)
				BarCorner.Name = "BarCorner"
				BarCorner.Parent = Bar
				Sliderboxframe.Name = "Background2"
				Sliderboxframe.Parent = SliderFrame
				Sliderboxframe.AnchorPoint = Vector2.new(1, 0)
				Sliderboxframe.Position = UDim2.new(1, -10, 0, 5)
				Sliderboxframe.Size = UDim2.new(0, 150, 0, 25)
				Sliderboxframe.BackgroundColor3 = getgenv().UIColor["Background 2 Color"]
				Sliderbox.CornerRadius = UDim.new(0, 4)
				Sliderbox.Name = "Sliderbox"
				Sliderbox.Parent = Sliderboxframe
				Sliderbox_2.Name = "TextColor"
				Sliderbox_2.Parent = Sliderboxframe
				Sliderbox_2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Sliderbox_2.BackgroundTransparency = 1.000
				Sliderbox_2.Size = UDim2.new(1, 0, 1, 0)
				Sliderbox_2.Font = Enum.Font.GothamBold
				Sliderbox_2.Text = ""
				Sliderbox_2.TextSize = 14.000
				Sliderbox_2.TextColor3 = getgenv().UIColor["Text Color"]
				SliderButton.MouseEnter:Connect(function()
					TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						BackgroundColor3 = getgenv().UIColor["Slider Highlight Color"]
					}):Play()
				end)
				SliderButton.MouseLeave:Connect(function()
					TweenService:Create(Bar, TweenInfo.new(getgenv().UIColor["Tween Animation 2 Speed"]), {
						BackgroundColor3 = getgenv().UIColor["Slider Line Color"]
					}):Play()
				end)
				local callBackAndSetText = function(val)
					Sliderbox_2.Text = val
					Callback(tonumber(val))
				end
				if DefaultValue then
					if DefaultValue <= minValue then
						DefaultValue = minValue
					elseif DefaultValue >= maxValue then
						DefaultValue = maxValue
					end
					Sliderbox_2.Text = tostring(DefaultValue)
					Bar.Size = UDim2.new(1 - ((maxValue - DefaultValue) / (maxValue - minValue)), 0, 0, 6)
				end
				local dragging = false
				local dragInput
				local holdTime = 0 -- Time to hold before dragging is enabled
				local holdStarted = 0

						-- Function to detect the start of dragging (for both mouse and touch)
				local function onInputBegan(input)
					if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
						holdStarted = tick() -- Record the time when holding starts
						
								-- Listen for release to stop dragging
						input.Changed:Connect(function()
							if input.UserInputState == Enum.UserInputState.End then
								dragging = false
								holdStarted = 0 -- Reset the hold timer
							end
						end)
					end
				end
						
						-- Function to detect when dragging stops
				local function onInputEnded(input)
					if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
						dragging = false
						holdStarted = 0 -- Reset the hold timer
					end
				end

						-- Detect input movement (for both mouse and touch)
				local function onInputChanged(input)
					if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
						dragInput = input
					end
				end
						
						-- Connect the events
				SliderButton.InputBegan:Connect(onInputBegan)
				SliderButton.InputEnded:Connect(onInputEnded)
				SliderButton.InputChanged:Connect(onInputChanged)
						
						-- RenderStepped updates the position while dragging
				RunService.RenderStepped:Connect(function()
					if holdStarted > 0 and (tick() - holdStarted >= holdTime) and not dragging then
						dragging = true
					end
					if dragging and dragInput then
						local value = Setting.Rouding and  tonumber(string.format("%.".. Setting.Rouding or 1 .."f", (((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))) or math.floor((((tonumber(maxValue) - tonumber(minValue)) / SizeChia) * Bar.AbsoluteSize.X) + tonumber(minValue))
						pcall(function()
							callBackAndSetText(value)
						end)
						Bar.Size = UDim2.new(0, math.clamp(dragInput.Position.X - Bar.AbsolutePosition.X, 0, SizeChia), 0, 6)
					end
				end)
				local function GetSliderValue(Value)
					if tonumber(Value) <= minValue then
						Bar.Size = UDim2.new(0, (0 * SizeChia), 0, 6)
						callBackAndSetText(minValue)
					elseif tonumber(Value) >= maxValue then
						Bar.Size = UDim2.new(0, (maxValue  /  maxValue * SizeChia), 0, 6)
						callBackAndSetText(maxValue)
					else
						Bar.Size = UDim2.new(1 - ((maxValue - Value) / (maxValue - minValue)), 0, 0, 6)
						callBackAndSetText(Value)
					end
				end
				Sliderbox_2.FocusLost:Connect(function()
					GetSliderValue(Sliderbox_2.Text)
				end)
				local slider_function = {}
				function slider_function.SetValue(Value)
					GetSliderValue(Value)
				end
				local controlData = {
                    Name = TitleText,
                    Section = Section,
                    Element = SliderFrame,
                    SectionName = Section_Name,
                    TabName = Page_Name,
                    TabButton = PageName
                }
                table.insert(getgenv().AllControls, controlData)
                
                if Callback and DefaultValue then
                    pcall(Callback, DefaultValue)
                end
                
				return slider_function
			end
			return sectionFunction
		end
        local pagefunc = {}
        function pagefunc:AddLeftGroupbox(name)
            return pageFunction:AddSection(name)
        end
        function pagefunc:AddRightGroupbox(name)
            return pageFunction:AddSection(name)
        end
		return pagefunc
        end

	return Main_Function
end

return Library
end)()

--[[
	VexHub · Auto Fruit Puzzle
	Automatiza a Árvore de Habilidades (Hidden Abilities) da fruta equipada:
	analisa a fruta + nível do jogador, farma quests/maestria, mostra os
	materiais necessários em uma janela separada e avisa quando a fruta
	estiver 100% upgradada.
--]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local Workspace = game:GetService("Workspace")
local CollectionService = game:GetService("CollectionService")

local LocalPlayer = Players.LocalPlayer

local CFG = {
	NPC = "Mysterious Scientist",
	Accent = Color3.fromRGB(255, 43, 43),
	Green = Color3.fromRGB(120, 255, 150),
	SoftWhite = Color3.fromRGB(235, 235, 230),
	Muted = Color3.fromRGB(175, 175, 180),

	TweenSpeedNear = 180,
	TweenSpeedFar = 150,
	Hover = 21,
	HitMin = 0.13,
	HitMax = 0.21,
	ClickChance = 0.35,
	SkillChance = 0.5,
	ScanRadius = 280,
	MaxTargets = 4,
	MaxRuntime = 45 * 60,
	MaterialsWait = 3.6,
}

local BAD_MOBS = { "boss", "raid", "leviathan", "hydra", "kitsune", "terror", "seabeast", "sea beast" }
local SKILL_KEYS = { "Z", "X", "C", "V" }

local Run = { active = false, stop = false, thread = nil }
local FarmStop = { stop = false }

----------------------------------------------------------------------
-- utilitários
----------------------------------------------------------------------
local LogFile = { path = "VexHubLogs/vexhub_log.txt", buffer = {}, all = "" }

local function logFlush()
	if #LogFile.buffer == 0 then
		return
	end
	local chunk = table.concat(LogFile.buffer, "\n") .. "\n"
	LogFile.buffer = {}
	if type(appendfile) == "function" then
		pcall(function()
			appendfile(LogFile.path, chunk)
		end)
	elseif type(writefile) == "function" then
		LogFile.all = LogFile.all .. chunk
		if #LogFile.all > 2000000 then
			LogFile.all = string.sub(LogFile.all, -1000000)
		end
		pcall(function()
			writefile(LogFile.path, LogFile.all)
		end)
	end
end

local function logInit()
	if type(makefolder) == "function" then
		pcall(function()
			makefolder("VexHubLogs")
		end)
	end
	if type(writefile) == "function" then
		local header = "=== VexHub session " .. os.date("%Y-%m-%d %H:%M:%S") .. " ===\n"
		local ok = pcall(function()
			writefile(LogFile.path, header)
		end)
		if ok then
			LogFile.all = header
		end
	end
end

logInit()

local function log(msg)
	local line = os.date("%H:%M:%S") .. " " .. tostring(msg)
	print("[VexHub] " .. tostring(msg))
	LogFile.buffer[#LogFile.buffer + 1] = line
	if #LogFile.buffer >= 10 then
		logFlush()
	end
end

task.spawn(function()
	while task.wait(10) do
		logFlush()
	end
end)

log("Logger iniciado path=" .. LogFile.path .. " appendfile=" .. type(appendfile) .. " writefile=" .. type(writefile) .. " makefolder=" .. type(makefolder))
logFlush()

local function rand(a, b)
	return a + math.random() * (b - a)
end

local function sleepRand(a, b)
	task.wait(rand(a, b))
end

local function humanPause()
	if math.random() < 0.10 then
		task.wait(rand(0.22, 0.55))
	end
end

local function char()
	return LocalPlayer.Character
end

local function hrp()
	local c = char()
	return c and c:FindFirstChild("HumanoidRootPart") or nil
end

local function hum()
	local c = char()
	return c and c:FindFirstChildOfClass("Humanoid") or nil
end

local function alive()
	local h = hum()
	return h ~= nil and h.Health > 0 and hrp() ~= nil
end

----------------------------------------------------------------------
-- janela de status (separada da GUI principal)
----------------------------------------------------------------------
local Panel = {}
local UI = { rows = {} }

local function mk(class, parent, props)
	local o = Instance.new(class)
	if props then
		for k, v in pairs(props) do
			pcall(function()
				o[k] = v
			end)
		end
	end
	if parent then
		o.Parent = parent
	end
	return o
end

local function setDrag(handle, target)
	local dragging, startPos, startInput = false, nil, nil
	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			startPos = target.Position
			startInput = input.Position
		end
	end)
	handle.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
	handle.InputChanged:Connect(function(input)
		if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
			local delta = input.Position - startInput
			target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
end

function Panel:Build()
	if UI.Main and UI.Main.Parent then
		return
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "VexHub Status"
	gui.ResetOnSpawn = false
	gui.IgnoreGuiInset = true
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	local ok = pcall(function()
		gui.Parent = game:GetService("CoreGui")
	end)
	if not ok or not gui.Parent then
		gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
	end
	UI.Gui = gui

	local main = mk("Frame", gui, {
		Name = "Status",
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -14, 0.5, 0),
		Size = UDim2.fromOffset(430, 274),
		BackgroundColor3 = Color3.fromRGB(18, 18, 22),
		BorderSizePixel = 0,
		Visible = false,
	})
	UI.Main = main
	mk("UICorner", main, { CornerRadius = UDim.new(0, 12) })
	local stroke = mk("UIStroke", main, { Thickness = 1.6, Transparency = 0.25 })
	stroke.Color = CFG.Accent
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

	local bar = mk("Frame", main, {
		Name = "TopBar",
		Position = UDim2.new(0, 0, 0, 0),
		Size = UDim2.new(1, 0, 0, 34),
		BackgroundColor3 = Color3.fromRGB(28, 28, 34),
		BorderSizePixel = 0,
	})
	mk("UICorner", bar, { CornerRadius = UDim.new(0, 12) })
	mk("Frame", bar, {
		Position = UDim2.new(0, 0, 1, -12),
		Size = UDim2.new(1, 0, 0, 12),
		BackgroundColor3 = Color3.fromRGB(28, 28, 34),
		BorderSizePixel = 0,
	})
	UI.Bar = bar
	setDrag(bar, main)

	mk("TextLabel", bar, {
		Position = UDim2.new(0, 14, 0, 0),
		Size = UDim2.new(1, -50, 1, 0),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamBold,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		RichText = true,
		Text = '<font color="#FF2B2B">VEXHUB</font>  ·  AUTO FRUIT PUZZLE',
		TextColor3 = CFG.SoftWhite,
	})

	local close = mk("TextButton", bar, {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -8, 0.5, 0),
		Size = UDim2.fromOffset(24, 24),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamBold,
		Text = "×",
		TextSize = 18,
		TextColor3 = CFG.Muted,
	})
	close.MouseButton1Click:Connect(function()
		Run.stop = true
		Panel.action("Parando com segurança...")
	end)

	UI.Fruit = mk("TextLabel", main, {
		Position = UDim2.new(0, 16, 0, 42),
		Size = UDim2.new(1, -32, 0, 18),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamMedium,
		TextSize = 12,
		TextXAlignment = Enum.TextXAlignment.Left,
		Text = "Analisando fruta...",
		TextColor3 = CFG.SoftWhite,
	})

	UI.Action = mk("TextLabel", main, {
		Position = UDim2.new(0, 16, 0, 62),
		Size = UDim2.new(1, -32, 0, 34),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamBold,
		TextSize = 13,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		Text = "Aguardando...",
		TextColor3 = Color3.fromRGB(255, 210, 210),
	})

	mk("TextLabel", main, {
		Position = UDim2.new(0, 16, 0, 100),
		Size = UDim2.new(1, -32, 0, 16),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamBold,
		TextSize = 11,
		TextXAlignment = Enum.TextXAlignment.Left,
		Text = "QUESTS  ·  MAESTRIA  ·  MATERIAIS",
		TextColor3 = CFG.Accent,
	})

	local list = mk("ScrollingFrame", main, {
		Position = UDim2.new(0, 14, 0, 120),
		Size = UDim2.new(1, -28, 0, 110),
		BackgroundColor3 = Color3.fromRGB(24, 24, 30),
		BorderSizePixel = 0,
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = CFG.Accent,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
	})
	mk("UICorner", list, { CornerRadius = UDim.new(0, 8) })
	mk("UIPadding", list, {
		PaddingTop = UDim.new(0, 6),
		PaddingBottom = UDim.new(0, 6),
		PaddingLeft = UDim.new(0, 8),
		PaddingRight = UDim.new(0, 8),
	})
	local layout = mk("UIListLayout", list, {
		SortOrder = Enum.SortOrder.LayoutOrder,
		Padding = UDim.new(0, 4),
	})
	layout.Name = "Rows"
	UI.List = list

	UI.BarBack = mk("Frame", main, {
		Position = UDim2.new(0, 16, 1, -22),
		Size = UDim2.new(1, -90, 0, 7),
		BackgroundColor3 = Color3.fromRGB(38, 38, 46),
		BorderSizePixel = 0,
	})
	mk("UICorner", UI.BarBack, { CornerRadius = UDim.new(1, 0) })
	UI.BarFill = mk("Frame", UI.BarBack, {
		Size = UDim2.new(0, 0, 1, 0),
		BackgroundColor3 = CFG.Accent,
		BorderSizePixel = 0,
	})
	mk("UICorner", UI.BarFill, { CornerRadius = UDim.new(1, 0) })

	UI.Percent = mk("TextLabel", main, {
		Position = UDim2.new(1, -84, 1, -26),
		Size = UDim2.fromOffset(68, 16),
		BackgroundTransparency = 1,
		Font = Enum.Font.GothamBold,
		TextSize = 12,
		TextXAlignment = Enum.TextXAlignment.Right,
		Text = "0%",
		TextColor3 = CFG.SoftWhite,
	})
end

function Panel:Show()
	self:Build()
	UI.Main.Visible = true
end

function Panel:Hide()
	if UI.Main then
		UI.Main.Visible = false
	end
end

function Panel.action(text)
	Panel:Build()
	UI.Action.Text = text
	log(text)
end

function Panel:SetFruit(name, playerLevel)
	self:Build()
	local txt = "Fruta: " .. tostring(name)
	if playerLevel and playerLevel > 0 then
		txt = txt .. "   ·   Nível do jogador: " .. tostring(playerLevel)
	end
	UI.Fruit.Text = txt
end

function Panel:SetProgress(doneN, totalN)
	self:Build()
	local pct = 0
	if totalN and totalN > 0 then
		pct = math.floor((doneN / totalN) * 100)
	end
	TweenService:Create(UI.BarFill, TweenInfo.new(0.35, Enum.EasingStyle.Quad), {
		Size = UDim2.new(math.clamp(pct / 100, 0, 1), 0, 1, 0),
	}):Play()
	UI.Percent.Text = tostring(pct) .. "%"
end

function Panel:SetRows(rows)
	self:Build()
	for _, r in ipairs(UI.rows) do
		r:Destroy()
	end
	UI.rows = {}
	for i, row in ipairs(rows) do
		local color = row.met and CFG.Green or row.hot and CFG.Accent or CFG.SoftWhite
		local prefix = row.met and "✓  " or "•  "
		local lbl = mk("TextLabel", UI.List, {
			Name = "Row" .. i,
			LayoutOrder = i,
			Size = UDim2.new(1, 0, 0, 18),
			BackgroundTransparency = 1,
			Font = Enum.Font.GothamMedium,
			TextSize = 12,
			TextXAlignment = Enum.TextXAlignment.Left,
			Text = prefix .. tostring(row.text),
			TextColor3 = color,
		})
		UI.rows[#UI.rows + 1] = lbl
	end
	UI.List.CanvasPosition = Vector2.zero
end

----------------------------------------------------------------------
-- referências da rede do jogo
----------------------------------------------------------------------
local Net = ReplicatedStorage:WaitForChild("Modules"):WaitForChild("Net")
local RF_Ability = Net:WaitForChild("RF/AbilityProgressionFunction")
local RE_RegisterAttack = Net:WaitForChild("RE/RegisterAttack")
local RE_RegisterHit = Net:WaitForChild("RE/RegisterHit")
local RE_ServerSeat = Net:WaitForChild("RE/ServerSeat")

local ServerSeatUtil = nil
do
	local ok, mod = pcall(function()
		return require(ReplicatedStorage.Util.ServerSeatUtil)
	end)
	if ok and type(mod) == "table" then
		ServerSeatUtil = mod
	end
end

local SeatUtil = nil
do
	local ok, mod = pcall(function()
		return require(ReplicatedStorage.Util.SeatUtil)
	end)
	if ok and type(mod) == "table" then
		SeatUtil = mod
	end
end

local IslandDistanceFn = nil
do
	local inst = ReplicatedStorage:FindFirstChild("IslandDistance")
	if inst then
		local ok, mod = pcall(function()
			return require(inst)
		end)
		if ok and type(mod) == "function" then
			IslandDistanceFn = mod
		end
	end
end

local function islandDistAt(pos)
	if not IslandDistanceFn or not pos then
		return nil
	end
	local ok, v = pcall(IslandDistanceFn, pos)
	if ok and type(v) == "number" then
		return v
	end
	return nil
end

local RockLayout = nil
do
	local rg = ReplicatedStorage:FindFirstChild("RockGenerator")
	local inst = rg and rg:FindFirstChild("Layout")
	if inst then
		local ok, mod = pcall(function()
			return require(inst)
		end)
		if ok and type(mod) == "table" then
			RockLayout = mod
		end
	end
end

local function rockPushAt(pos, dirVec, size)
	if not RockLayout or not RockLayout.push or not pos or not dirVec or not size then
		return nil
	end
	local ok, v = pcall(function()
		local cf = CFrame.lookAt(pos, pos + dirVec)
		return RockLayout.push(cf, size, pos.Y - size.Y / 2, 1)
	end)
	if ok and typeof(v) == "Vector3" then
		return v.Magnitude
	end
	return nil
end
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local OnTalkToNPC = Remotes:WaitForChild("OnTalkToNPC")
local CommF = Remotes:WaitForChild("CommF_")
local CommE = Remotes:WaitForChild("CommE", 10)
local RF_CaveDungeonAction = Net:WaitForChild("RF/CaveDungeonAction")
local RF_SubmarineWorkerSpeak = Net:WaitForChild("RF/SubmarineWorkerSpeak")
local RF_SubmarineTransportation = Net:WaitForChild("RF/SubmarineTransportation")

-- PATCH: 2026-12-30 haki automatico ao iniciar a sessao/respawnar (pedido do
-- dono). Padrao convergente dos opensources lidos: Buso via CommF_ "Buso"
-- guardado por HasBuso no Character; Ken (v1/v2, mesmo remote) via
-- CommE "Ken",true guardado por tag Ken/KenActive e respeitando KenDisabled.
local hakiLatchFor, hakiLatchAt = nil, 0

local function ensureHakis(tag)
	local c = char()
	if not c then
		return
	end
	-- PATCH: 2026-12-30 (revisao) latch de 5s por personagem (init+respawn+
	-- sessao nao duplicam no lag de replicacao) + recheck pos-invoke no log.
	if hakiLatchFor == c and os.clock() - hakiLatchAt < 5 then
		return
	end
	hakiLatchFor, hakiLatchAt = c, os.clock()
	if not c:FindFirstChild("HasBuso") then
		local okB, resB = pcall(function()
			return CommF:InvokeServer("Buso")
		end)
		log(("HAKI Buso ativado tag=%s ok=%s res=%s"):format(tostring(tag), tostring(okB), tostring(resB)))
		task.wait(0.3)
		local hasB2 = c.Parent ~= nil and c:FindFirstChild("HasBuso") ~= nil
		log(("HAKI Buso recheck tag=%s hasBuso=%s"):format(tostring(tag), tostring(hasB2)))
		-- PATCH: 2026-12-30 (revisao4) recheck falso pode ser so lag de
		-- replicacao com o 1o invoke ja valendo: rele de novo em ~1,5s e so
		-- entao retry (evita desligar se o remote alternar estado).
		if not hasB2 and c.Parent ~= nil then
			task.wait(1.2)
			local hasB3 = c.Parent ~= nil and c:FindFirstChild("HasBuso") ~= nil
			log(("HAKI Buso recheck2 tag=%s hasBuso=%s"):format(tostring(tag), tostring(hasB3)))
			if not hasB3 and c.Parent ~= nil then
				local okB2, resB2 = pcall(function()
					return CommF:InvokeServer("Buso")
				end)
				task.wait(0.4)
				log(("HAKI Buso retry tag=%s ok=%s res=%s hasBuso=%s"):format(tostring(tag), tostring(okB2), tostring(resB2), tostring(c.Parent ~= nil and c:FindFirstChild("HasBuso") ~= nil)))
			end
		end
	end
	-- PATCH: 2026-12-30 (revisao3) indicadores separados + log de skip: sem
	-- isso o log de 09:37:42 nao distinguira "Ken ja ativo" de "guard travado".
	local kenTag, kenAttrP, kenAttrC = false, false, false
	pcall(function()
		kenTag = CollectionService:HasTag(c, "Ken")
	end)
	pcall(function()
		kenAttrP = LocalPlayer:GetAttribute("KenActive") == true
	end)
	pcall(function()
		kenAttrC = c:GetAttribute("KenActive") == true
	end)
	local kenOn = kenTag or kenAttrP or kenAttrC
	local kenDisabled = c:FindFirstChild("KenDisabled") ~= nil
	if kenOn then
		log(("HAKI Ken ja ativo tag=%s kenTag=%s kenAttrP=%s kenAttrC=%s"):format(tostring(tag), tostring(kenTag), tostring(kenAttrP), tostring(kenAttrC)))
	elseif kenDisabled then
		log(("HAKI Ken bloqueado tag=%s (KenDisabled presente)"):format(tostring(tag)))
	end
	if not kenOn and not kenDisabled and CommE then
		local okK, errK = pcall(function()
			CommE:FireServer("Ken", true)
		end)
		log(("HAKI Ken ativado/v1v2 tag=%s ok=%s err=%s"):format(tostring(tag), tostring(okK), tostring(errK)))
		task.wait(0.3)
		local kenAfter = false
		pcall(function()
			kenAfter = CollectionService:HasTag(c, "Ken")
		end)
		log(("HAKI Ken recheck tag=%s kenTag=%s"):format(tostring(tag), tostring(kenAfter)))
	end
end

LocalPlayer.CharacterAdded:Connect(function()
	task.wait(1)
	ensureHakis("respawn")
end)

task.spawn(function()
	for _ = 1, 20 do
		if char() then
			ensureHakis("init")
			return
		end
		task.wait(0.5)
	end
end)

local AbilityModel = nil
do
	local ok, mod = pcall(function()
		return require(ReplicatedStorage.React.Components.AbilityTree.Model)
	end)
	if ok and type(mod) == "table" and type(mod.build) == "function" then
		AbilityModel = mod
	else
		-- PATCH: 2026-12-30 (revisão puzzle) falha de require NÃO é silenciosa:
		-- sem este log, o fallback parecia "Model.build falhou" quando o
		-- módulo sequer carregou.
		log("Puzzle: require AbilityTree.Model falhou (" .. tostring(mod) .. ") — fallback Slots do _core ativo.")
	end
end

----------------------------------------------------------------------
-- movimento suave (parte âncora + sincronização por Heartbeat)
----------------------------------------------------------------------
local Anchor = nil
local Moving = false
local HoverHold = false

local function ensureAnchor()
	if Anchor and Anchor.Parent then
		return Anchor
	end
	local a = Instance.new("Part")
	a.Name = "VexHubPath"
	a.Size = Vector3.new(1, 1, 1)
	a.Transparency = 1
	a.Anchored = true
	a.CanCollide = false
	pcall(function()
		a.CanQuery = false
		a.CanTouch = false
	end)
	a.Parent = Workspace
	Anchor = a
	return a
end

RunService.Heartbeat:Connect(function()
	if not (Moving or HoverHold) or not Anchor then
		return
	end
	local root = hrp()
	if root then
		root.CFrame = Anchor.CFrame
		pcall(function()
			root.AssemblyLinearVelocity = Vector3.zero
		end)
	end
end)

local function setCharCollide(on)
	local c = char()
	if not c then
		return nil
	end
	local saved = {}
	for _, p in ipairs(c:GetChildren()) do
		if p:IsA("BasePart") then
			saved[p] = p.CanCollide
			pcall(function()
				p.CanCollide = on
			end)
		end
	end
	return saved
end

local function restoreCharCollide(saved)
	if not saved then
		return
	end
	for p, v in pairs(saved) do
		pcall(function()
			p.CanCollide = v
		end)
	end
end

local moveToBusy = false

local function moveTo(targetPos, speed)
	-- PATCH: 2026-12-30 (revisao) trava anti-concorrencia (Run+AF nao dividem
	-- Anchor/CanCollide), travessia em pcall com cleanup garantido, stall/
	-- deadline/cap de segmentos, stops de Run E Farm, HoverHold=false na
	-- entrada (Moving cobre o pin; true so apos chegada confirmada).
	if moveToBusy or not alive() then
		return false
	end
	HoverHold = false
	moveToBusy = true
	local savedCollide = nil
	local result = false
	local function cleanup()
		restoreCharCollide(savedCollide)
		savedCollide = nil
		Moving = false
		moveToBusy = false
	end
	local okTrav, travErr = pcall(function()
		local a = ensureAnchor()
		local root = hrp()
		if not root then
			return
		end
		local dist0 = (targetPos - root.Position).Magnitude
		if dist0 < 2.5 then
			a.CFrame = root.CFrame
			result = true
			return
		end
		local spd = speed or (dist0 <= 15 and CFG.TweenSpeedNear or CFG.TweenSpeedFar)
		savedCollide = setCharCollide(false)
		local stepLen = 60
		local segCount = 0
		local stallSegs = 0
		local lastSegDist = dist0
		local deadline = os.clock() + math.max(dist0 / spd * 3, 60) + 30
		while true do
			segCount = segCount + 1
			root = hrp()
			if not root or Run.stop or FarmStop.stop or not alive() or segCount > 600 or os.clock() > deadline then
				return
			end
			local toGo = targetPos - root.Position
			local dist = toGo.Magnitude
			-- PATCH: 2026-12-30 (revisao3) chegada tolerada de 25 studs (mesma
			-- da re-medida final): perto do alvo o rubberband mantinha dist
			-- 4-16 e o stall abortava viagem boa (log 09:38:23-37).
			if dist <= 25 then
				break
			end
			if dist > 25 and dist > lastSegDist - 1 then
				stallSegs = stallSegs + 1
				if stallSegs >= 8 then
					-- PATCH: 2026-12-30 (rework2) perto do alvo (<=120), snap final
					-- em vez de abortar: rubberband submerso segurava dist=75
					-- (log 11:20:41) e a viagem boa morria no fim.
					if dist <= 120 then
						log(("moveTo snap final dist=%d alvo=%s"):format(math.floor(dist), tostring(targetPos)))
						a.CFrame = CFrame.new(targetPos)
						root.CFrame = CFrame.new(targetPos)
						break
					end
					log(("moveTo stall abort: dist=%d alvo=%s"):format(math.floor(dist), tostring(targetPos)))
					return
				end
			else
				stallSegs = 0
			end
			lastSegDist = dist
			local segPos = dist > stepLen and (root.Position + toGo.Unit * stepLen) or targetPos
			local segDist = (segPos - root.Position).Magnitude
			a.CFrame = root.CFrame
			Moving = true
			local tw = TweenService:Create(a, TweenInfo.new(math.max(segDist / spd, 0.12), Enum.EasingStyle.Linear), { CFrame = CFrame.new(segPos) })
			tw:Play()
			while tw.PlaybackState == Enum.PlaybackState.Playing do
				if Run.stop or FarmStop.stop or not alive() then
					tw:Cancel()
					return
				end
				task.wait(0.07)
			end
			Moving = false
			task.wait()
		end
		-- re-medida 1 frame depois (Heartbeat ja pinou o HRP no Anchor)
		task.wait()
		root = hrp()
		if root then
			local fd = (targetPos - root.Position).Magnitude
			if fd > 25 then
				log(("moveTo nao chegou: distFinal=%d alvo=%s"):format(math.floor(fd), tostring(targetPos)))
				return
			end
			a.CFrame = CFrame.new(targetPos)
			result = true
		end
	end)
	if not okTrav then
		log("moveTo erro interno: " .. tostring(travErr))
	end
	cleanup()
	if result then
		HoverHold = true
	end
	return result
end

local function moveToStepped(targetPos, step)
	step = step or 100
	local root = hrp()
	if not root then
		return false
	end
	local guard = 0
	while (targetPos - root.Position).Magnitude > step and guard < 40 and not Run.stop and not FarmStop.stop and alive() do
		guard = guard + 1
		local dir = targetPos - root.Position
		local mid = root.Position + dir.Unit * step
		if not moveTo(mid) then
			return false
		end
		task.wait(0.12)
		root = hrp()
		if not root then
			return false
		end
		if root.Position.Y > -100 then
			log("moveToStepped aborted: surfaced Y=" .. math.floor(root.Position.Y))
			return false
		end
	end
	return moveTo(targetPos)
end

local function holdPosition(cf)
	local a = ensureAnchor()
	a.CFrame = cf
	HoverHold = true
	local root = hrp()
	if root then
		root.CFrame = cf
	end
end

-- PATCH: 2026-12-30 (bringmob) estado do bring consolidado em UMA tabela
-- (limite de 200 registradores locais do chunk Luau: 8 locals novos
-- estouraram). hold do mob trazido = BodyVelocity zero (bf_dnv.lua:575-582),
-- liberado junto com o hover para nao deixar mob preso flutuando.
local Bring = { holdPart = nil, holdBv = nil, holdHum = nil, tween = nil, denyAt = 0, okEnemy = nil, okAt = 0, simAt = 0, orgWS = nil, orgJP = nil, orgCC = nil }

function Bring.release()
	-- PATCH: 2026-12-30 (bringmob revisao) cancela tween em voo: sem isso o
	-- HRP de um mob ja liberado continuava sendo movido por ate 0,5s.
	if Bring.tween then
		pcall(function()
			Bring.tween:Cancel()
		end)
		Bring.tween = nil
	end
	-- PATCH: 2026-12-30 (farm rework) cancela tambem os tweens do bring em
	-- grupo (Bring.bringGroup): soltar o alvo nao pode deixar os demais
	-- mobs do pacote sendo movidos por ate 0,5s.
	if Bring.groupTweens then
		-- PATCH: 2026-12-30 (revisão) groupTweens virou mapa HRP->tween
		-- (um tween vivo por mob); release cancela todos por valor.
		for _, tw in pairs(Bring.groupTweens) do
			pcall(function()
				tw:Cancel()
			end)
		end
		Bring.groupTweens = nil
	end
	if Bring.holdBv then
		pcall(function()
			Bring.holdBv:Destroy()
		end)
	end
	-- PATCH: 2026-12-30 (bringmob) restaura o mob ao soltar o hold: sem isso
	-- um mob abandonado (alvo trocado/fora de alcance) ficava congelado para
	-- sempre com WalkSpeed=0 e CanCollide=false.
	if Bring.holdHum then
		pcall(function()
			if Bring.orgWS then
				Bring.holdHum.WalkSpeed = Bring.orgWS
			end
			if Bring.orgJP then
				Bring.holdHum.JumpPower = Bring.orgJP
			end
		end)
	end
	if Bring.holdPart and Bring.orgCC ~= nil then
		pcall(function()
			Bring.holdPart.CanCollide = Bring.orgCC
		end)
	end
	Bring.holdPart, Bring.holdBv, Bring.holdHum = nil, nil, nil
	Bring.orgWS, Bring.orgJP, Bring.orgCC = nil, nil, nil
end

local function releaseHover()
	HoverHold = false
	Moving = false
	Bring.release()
end

local function hoverCFrame(epos, fromPos, hoverY)
	local back = fromPos - epos
	back = Vector3.new(back.X, 0, back.Z)
	if back.Magnitude < 0.01 then
		-- PATCH: 2026-12-30 (bringmob) mob ja puxado para a vertical do player:
		-- mantem o XZ atual e olha para o mob. O fallback (0,0,6) somava +6
		-- studs em +Z a cada hit — player e mob derivando juntos quando o
		-- bring dava certo (bug latente que so aparecia com bring ativo).
		local stay = Vector3.new(fromPos.X, epos.Y + hoverY, fromPos.Z)
		return CFrame.lookAt(stay, epos, Vector3.new(0, 0, -1))
	end
	local hoverPos = epos + back.Unit * 6 + Vector3.new(0, hoverY, 0)
	return CFrame.lookAt(hoverPos, epos, Vector3.new(0, 0, -1))
end

local BOAT_TYPE = "Guardian"
local Boat = { model = nil, seat = nil }

local function findBoatSeat(boat)
	if not boat then
		return nil
	end
	local helmSeat, anySeat = nil, nil
	for _, d in ipairs(boat:GetDescendants()) do
		if d:IsA("BasePart") and d:HasTag("ServerSeat") then
			anySeat = anySeat or d
			if d:GetAttribute("ServerSeatRole") == "Helm" then
				helmSeat = d
				break
			end
		end
	end
	if helmSeat then
		return helmSeat
	end
	if anySeat then
		return anySeat
	end
	local byName = boat:FindFirstChild("VehicleSeat", true)
	if byName then
		return byName
	end
	local byClass = boat:FindFirstChildWhichIsA("VehicleSeat", true)
	if byClass then
		return byClass
	end
	return boat:FindFirstChildWhichIsA("Seat", true)
end

local function findSeatByOccupant()
	for _, p in ipairs(CollectionService:GetTagged("ServerSeat")) do
		if p:GetAttribute("ServerSeatOccupant") == LocalPlayer.UserId then
			return p
		end
	end
	return nil
end

local function isServerSeatedNow()
	local c = char()
	return c ~= nil and c:HasTag("ServerSeated")
end

local function sitBlockedNow()
	local c = char()
	local h = hum()
	if SeatUtil and c then
		local ok, v = pcall(SeatUtil.isSitBlocked, c)
		if ok then
			return v == true
		end
	end
	if h then
		local ok, v = pcall(function()
			return h:GetAttribute("BlockSit") == true
		end)
		if ok and v then
			return true
		end
	end
	if c then
		for _, ch in ipairs(c:GetChildren()) do
			if ch:GetAttribute("BlockSit") == true then
				return true
			end
		end
	end
	return false
end

local function applyBoatNoclip(boat, quiet)
	if not boat then
		return 0
	end
	local n = 0
	for _, d in ipairs(boat:GetDescendants()) do
		if d:IsA("BasePart") then
			pcall(function()
				d.CanCollide = false
			end)
			n = n + 1
		end
	end
	if not quiet then
		-- PATCH: 2026-12-30 noclip cliente mantido (deck/personagem), mas o
		-- avanco do barco e do servidor: Sim.isBlocked exclui o proprio barco
		-- e testa mapa/procedural — parede real nao atravessa com CanCollide.
		log(("BOAT noclip(cliente) applied boat=%s parts=%d (avanco e servidor; recovery=eixo+respawn)"):format(tostring(boat.Name), n))
	end
	return n
end

local function findNewBoatSince(before, typeName)
	local folder = Workspace:FindFirstChild("Boats")
	if not folder then
		return nil
	end
	local root = hrp()
	local bestType, bestTypeD = nil, nil
	local bestAny, bestAnyD = nil, nil
	local newCount, candCount = 0, 0
	local newNames = {}
	for _, b in ipairs(folder:GetChildren()) do
		if not before[b] then
			newCount = newCount + 1
			if #newNames < 4 then
				newNames[#newNames + 1] = b.Name
			end
			local seat = findBoatSeat(b)
			if seat then
				candCount = candCount + 1
				local d = root and (seat.Position - root.Position).Magnitude or 0
				if not bestAnyD or d < bestAnyD then
					bestAny, bestAnyD = b, d
				end
				if b.Name == typeName and (not bestTypeD or d < bestTypeD) then
					bestType, bestTypeD = b, d
				end
			end
		end
	end
	local pick = bestType or bestAny
	log(("BOAT delta type=%s newChildren=%d seatCandidates=%d pick=%s pickDist=%s newNames=[%s]"):format(tostring(typeName), newCount, candCount, tostring(pick and pick.Name), tostring(pick == bestType and bestTypeD or bestAnyD), table.concat(newNames, ", ")))
	return pick
end

local KNOWN_BOAT_DEALER_POS = Vector3.new(-16927.451, 9.086, 433.864)

local function findNearestBoatDealer()
	local root = hrp()
	if not root then
		return nil
	end
	local bestPos, bestD, bestSource = nil, nil, nil
	local counts = { WS = 0, RS = 0 }
	local function scan(folder, label)
		if not folder then
			return
		end
		for _, m in ipairs(folder:GetChildren()) do
			if m.Name == "Boat Dealer" then
				counts[label] = counts[label] + 1
				local ok, cf = pcall(function()
					return m:GetPivot()
				end)
				if ok then
					local d = (cf.Position - root.Position).Magnitude
					if not bestD or d < bestD then
						bestPos, bestD, bestSource = cf.Position, d, label
					end
				end
			end
		end
	end
	scan(Workspace:FindFirstChild("NPCs"), "WS")
	scan(ReplicatedStorage:FindFirstChild("NPCs"), "RS")
	if bestPos then
		return { Name = "Boat Dealer", Pos = bestPos, Dist = bestD, Source = bestSource, WsCount = counts.WS, RsCount = counts.RS }
	end
	return { Name = "Boat Dealer (coord scripts)", Pos = KNOWN_BOAT_DEALER_POS, Dist = (KNOWN_BOAT_DEALER_POS - root.Position).Magnitude, Source = "fallback-coord", WsCount = counts.WS, RsCount = counts.RS }
end

local function ensureBoatSeated()
	local h = hum()
	log(("BOAT ensure start sit=%s seatPart=%s cachedModel=%s cachedSeatParent=%s root=%s"):format(
		tostring(h and h.Sit),
		tostring(h and h.SeatPart and h.SeatPart.Name),
		tostring(Boat.model and Boat.model.Name),
		tostring(Boat.seat and Boat.seat.Parent ~= nil),
		tostring(hrp() and hrp().Position)))
	if h and h.Sit and (h.SeatPart ~= nil or isServerSeatedNow()) then
		local adopted = h.SeatPart or findSeatByOccupant()
		if adopted then
			Boat.seat = adopted
			Boat.model = adopted.Parent
			log(("BOAT already sitting seat=%s model=%s serverSeated=%s — adotando seat atual"):format(tostring(adopted.Name), tostring(Boat.model and Boat.model.Name), tostring(isServerSeatedNow())))
			logFlush()
			return Boat.seat
		end
		log("BOAT already sitting but seat not resolvable (SeatPart=nil, occupant lookup empty)")
	end
	local boat = nil
	if Boat.model and Boat.model.Parent and Boat.seat and Boat.seat.Parent then
		local rootNow = hrp()
		local dSeat = rootNow and (Boat.seat.Position - rootNow.Position).Magnitude or -1
		if dSeat >= 0 and dSeat <= 2500 then
			boat = Boat.model
			log("BOAT reusing cached purchased boat=" .. tostring(boat.Name))
		else
			log(("BOAT cached boat far dist=%d — not returning to sit, flying on foot"):format(dSeat and math.floor(dSeat) or -1))
			logFlush()
			return nil
		end
	end
	if not boat then
		local before = {}
		local beforeCount = 0
		local folder0 = Workspace:FindFirstChild("Boats")
		if folder0 then
			for _, b in ipairs(folder0:GetChildren()) do
				before[b] = true
				beforeCount = beforeCount + 1
			end
		end
		log(("BOAT snapshot before=%d boatsFolder=%s"):format(beforeCount, tostring(folder0 ~= nil)))
		-- PATCH: 2026-12-30 (rework) dealer mais perto via finder existente;
		-- coord fixa de Tiki so como fallback.
		local dealer = nil
		if type(findNearestBoatDealer) == "function" then
			local okD, dFound = pcall(findNearestBoatDealer)
			if okD then
				dealer = dFound
			end
		end
		if not dealer then
			dealer = { Name = "Boat Dealer (West Dock Tiki)", Pos = KNOWN_BOAT_DEALER_POS, Dist = 0, Source = "TikiWestDock", WsCount = 0, RsCount = 0 }
		end
		local bought = false
		if dealer then
			local dpos = dealer.Pos
			local root0 = hrp()
			log(("BOAT dealer found name=%s source=%s pos=%s distBefore=%s wsCount=%d rsCount=%d"):format(dealer.Name, tostring(dealer.Source), tostring(dpos), tostring(root0 and math.floor((dpos - root0.Position).Magnitude) or -1), dealer.WsCount or 0, dealer.RsCount or 0))
			Panel.action("Comprando barco no " .. tostring(dealer.Name) .. " (" .. BOAT_TYPE .. ")...")
			local arrived = moveTo(dpos + Vector3.new(0, 6, 0))
			local root = hrp()
			log(("BOAT travel to dealer arrived=%s distAfter=%s rootPos=%s stop=%s"):format(tostring(arrived), tostring(root and math.floor((dpos - root.Position).Magnitude) or -1), tostring(root and root.Position), tostring(Run.stop or FarmStop.stop)))
			if root and (dpos - root.Position).Magnitude <= 30 then
				local okBuy, buyRes = pcall(function()
					return CommF:InvokeServer("BuyBoat", BOAT_TYPE)
				end)
				log(("BOAT BuyBoat %s ok=%s resOrErr=%s"):format(BOAT_TYPE, tostring(okBuy), tostring(buyRes)))
				Panel.action("BuyBoat " .. BOAT_TYPE .. ": " .. tostring(buyRes))
				logFlush()
				bought = true
				task.wait(1.2)
				boat = findNewBoatSince(before, BOAT_TYPE)
				log("BOAT afterBuy1 boat=" .. tostring(boat and boat.Name))
				if not boat then
					local ok2, res2 = pcall(function()
						return CommF:InvokeServer("BuyBoat", "Dinghy")
					end)
					log(("BOAT BuyBoat Dinghy ok=%s resOrErr=%s"):format(tostring(ok2), tostring(res2)))
					Panel.action("Guardian indisponível — tentando Dinghy (grátis): " .. tostring(res2))
					logFlush()
					task.wait(1.2)
					boat = findNewBoatSince(before, "Dinghy")
					log("BOAT afterBuy2 boat=" .. tostring(boat and boat.Name))
				end
			else
				log(("BOAT buy NOT sent dist=%s root=%s"):format(tostring(root and math.floor((dpos - root.Position).Magnitude) or -1), tostring(root and root.Position)))
				Panel.action("Não cheguei ao Boat Dealer (distância=" .. tostring(root and math.floor((dpos - root.Position).Magnitude) or -1) .. ") — compra não enviada.")
			end
		else
			log("BOAT dealer not found anywhere (WS+RS templates) and no root position")
			Panel.action("Boat Dealer não localizado (sem posição do personagem) — compra automática não feita.")
		end
		if not boat then
			if bought then
				log("BOAT FAIL bought=true but no new boat instance appeared")
				Panel.action("Barco comprado não apareceu no spawn do dealer — seguindo voando (fallback).")
			else
				log("BOAT FAIL bought=false (dealer/arrival stage)")
				Panel.action("Seguindo voando (fallback) — compre um " .. BOAT_TYPE .. " manualmente no dealer e tente de novo.")
			end
			logFlush()
			return nil
		end
	end
	local seat = findBoatSeat(boat)
	if not seat then
		log("BOAT FAIL purchased boat has no VehicleSeat (by name or class) name=" .. tostring(boat.Name))
		logFlush()
		return nil
	end
	Boat.model, Boat.seat = boat, seat
	log(("BOAT seat found boat=%s seat=%s class=%s seatPos=%s tag=%s role=%s kind=%s"):format(tostring(boat.Name), tostring(seat.Name), tostring(seat.ClassName), tostring(seat.Position), tostring(seat:HasTag("ServerSeat")), tostring(seat:GetAttribute("ServerSeatRole")), tostring(seat:GetAttribute("ServerSeatKind"))))
	applyBoatNoclip(boat)
	local hPre = hum()
	local seatEnabled = false
	if hPre then
		local okE, vE = pcall(function()
			return hPre:GetStateEnabled(Enum.HumanoidStateType.Seated)
		end)
		seatEnabled = okE and vE == true
	end
	log(("BOAT sit precheck tag=%s occupant=%s disabled=%s seatedEnabled=%s sitBlocked=%s seatPartNil=%s health=%s"):format(
		tostring(seat:HasTag("ServerSeat")),
		tostring(seat:GetAttribute("ServerSeatOccupant")),
		tostring(seat:GetAttribute("ServerSeatDisabled")),
		tostring(seatEnabled),
		tostring(sitBlockedNow()),
		tostring(hPre and hPre.SeatPart == nil),
		tostring(hPre and hPre.Health)))
	local arrivedSeat = moveTo(seat.Position + Vector3.new(0, 4, 0))
	-- PATCH: 2026-12-30 (rework) janela maior + intervalo 1,6s (cooldown de
	-- resit do jogo e 3s; disparar Sit a cada 1,2s queimava a janela util).
	local sitDeadline = os.clock() + 9
	local nextSitFire = 0
	local h2 = hum()
	while os.clock() < sitDeadline and not Run.stop and not FarmStop.stop do
		holdPosition(seat.CFrame * CFrame.new(0, 1, 0))
		if seat:IsA("Seat") then
			local hh = hum()
			if hh then
				pcall(function()
					seat:Sit(hh)
				end)
			end
		end
		if os.clock() >= nextSitFire and not isServerSeatedNow() then
			nextSitFire = os.clock() + 1.6
			local okF, errF = pcall(function()
				RE_ServerSeat:FireServer("Sit", seat)
			end)
			log(("BOAT serverSit fire ok=%s err=%s"):format(tostring(okF), tostring(errF)))
		end
		h2 = hum()
		if (h2 and h2.Sit) or isServerSeatedNow() then
			break
		end
		task.wait(0.15)
	end
	local root2 = hrp()
	log(("BOAT sit attempt arrived=%s sit=%s serverSeated=%s seatPart=%s seatPartParent=%s occupant=%s distToSeat=%s"):format(
		tostring(arrivedSeat),
		tostring(h2 and h2.Sit),
		tostring(isServerSeatedNow()),
		tostring(h2 and h2.SeatPart and h2.SeatPart.Name),
		tostring(h2 and h2.SeatPart and h2.SeatPart.Parent and h2.SeatPart.Parent.Name),
		tostring(seat:GetAttribute("ServerSeatOccupant")),
		tostring(root2 and math.floor((seat.Position - root2.Position).Magnitude) or -1)))
	if (h2 and h2.Sit) or isServerSeatedNow() then
		logFlush()
		return seat
	end
	Panel.action("Não consegui sentar no barco — seguindo voando (fallback).")
	log("BOAT FAIL could not sit purchased boat (server-seat request rejected/not triggered)")
	logFlush()
	Boat.seat = nil
	return nil
end

-- (rework) cache/throttle do barco moram em BM (definido logo abaixo).

-- PATCH: 2026-12-30 (rework) telemetria oficial + probe de rollout: estado
-- via BoatController.getSailing (pcall, 1 tentativa) e Sim/World do jogo
-- require-ados sob demanda. Qualquer falha => fallback navegacao classica.
-- PATCH: 2026-12-30 (rework) estado consolidado em 1 registrador (limite de
-- 200 locais do chunk principal atingido nesta leva — nao voltar a espalhar).
local BM = { tried = false, gateAt = 0, lastRespawnAt = -600 }

BM.mods = function()
	-- PATCH: 2026-12-30 (rework review) latch so vale com algum require ok;
	-- falha transitória de replicacao retenta apos 30s (nao morre calado).
	if BM.tried and (BM.ctrl or BM.sim or BM.world) then
		return BM.ctrl, BM.sim, BM.world
	end
	if BM.tried and os.clock() - (BM.triedAt or 0) < 30 then
		return BM.ctrl, BM.sim, BM.world
	end
	BM.tried = true
	BM.triedAt = os.clock()
	pcall(function()
		BM.ctrl = require(ReplicatedStorage.Controllers.BoatController)
	end)
	pcall(function()
		BM.sim = require(ReplicatedStorage.Modules.Boats.Sim)
	end)
	pcall(function()
		BM.world = require(ReplicatedStorage.Modules.Boats.World)
	end)
	return BM.ctrl, BM.sim, BM.world
end

BM.sailing = function()
	local ctrl = BM.mods()
	if not ctrl then
		return nil
	end
	local st, stats, inp, prm = nil, nil, nil, nil
	pcall(function()
		st, stats, inp, prm = ctrl.getSailing()
	end)
	if type(st) ~= "table" then
		return nil
	end
	return st, stats, inp, prm
end

BM.probeTravel = function(steerAxis, st, stats, prm)
	local _, SimM, WorldM = BM.mods()
	if not SimM or not WorldM or not Boat.model or type(st) ~= "table" or type(prm) ~= "table" then
		return nil
	end
	if BM.pworldFor ~= Boat.model then
		local w = nil
		pcall(function()
			w = WorldM.forClient(Boat.model)
		end)
		BM.pworld, BM.pworldFor = w, Boat.model
	end
	local world = BM.pworld
	if not world then
		return nil
	end
	local function enc(x)
		local e = nil
		pcall(function()
			e = SimM.encodeAxis(x)
		end)
		return type(e) == "number" and e or math.floor(math.clamp(x, -1, 1) * 127)
	end
	local input = { throttle = enc(1), steer = enc(steerAxis), boost = false }
	-- PATCH: 2026-12-30 (rework review) clona o estado antes do rollout
	-- (getSailing pode devolver o estado VIVO do predictor do jogo; Sim.step
	-- muta world, possivelmente tambem o state) e restaura o world inteiro.
	local function cloneDeep(v, depth, seen)
		if type(v) ~= "table" or depth > 3 then
			return v
		end
		seen = seen or {}
		if seen[v] then
			return seen[v]
		end
		local c = {}
		seen[v] = c
		for k2, v2 in pairs(v) do
			c[k2] = cloneDeep(v2, depth + 1, seen)
		end
		return c
	end
	local worldSnap = {}
	for k2, v2 in pairs(world) do
		worldSnap[k2] = v2
	end
	local okRoll, newState = pcall(function()
		local s = cloneDeep(st, 0)
		for _ = 1, 30 do
			s = SimM.step(s, input, prm, stats, world)
		end
		return s
	end)
	for k2 in pairs(world) do
		if worldSnap[k2] == nil then
			world[k2] = nil
		end
	end
	for k2, v2 in pairs(worldSnap) do
		world[k2] = v2
	end
	if not okRoll or type(newState) ~= "table" or typeof(newState.position) ~= "Vector3" or typeof(st.position) ~= "Vector3" then
		if not BM.probeFailLogged then
			BM.probeFailLogged = true
			log("BOAT probe indisponivel (rollout falhou) — fallback navegacao")
		end
		return nil
	end
	return (newState.position - st.position).Magnitude
end

local function driveBoatTo(targetPos, timeoutSec)
	local seat = Boat.seat
	if not seat or not seat.Parent then
		log("BOAT drive abort: no seat")
		return false
	end
	local h0 = hum()
	if not h0 or not h0.Sit then
		log("BOAT drive abort: not seated sit=" .. tostring(h0 and h0.Sit))
		return false
	end
	-- PATCH: 2026-12-30 gate de entrada: aguardar ocupante+ServerSeated
	-- (timeout 15s, fallback prossegue) ANTES dos relogios de stuck/respawn.
	-- Decompile: sem predictor (modo server-driven) o cliente nem envia
	-- input; contar janelas de stuck com o gate fechado disparava unstick
	-- espurio. Ocupante confirmado nao prova modo, so evita o pior caso.
	releaseHover()
	local gateOpen = false
	-- PATCH: 2026-12-30 (revisao) cache do gate por seat (120s): se ocupante
	-- nunca replica neste modo, nao pagar +15s em toda chamada de drive.
	if BM.gateSeat == seat and os.clock() - BM.gateAt < 120 then
		gateOpen = true
		log("BOAT drive gate cached seat=" .. tostring(seat.Name))
	end
	do
		local tGate = os.clock()
		local occOk = false
		while os.clock() - tGate < 15 and not Run.stop and not FarmStop.stop and not gateOpen do
			if not seat.Parent then
				break
			end
			occOk = false
			pcall(function()
				occOk = seat:GetAttribute("ServerSeatOccupant") == LocalPlayer.UserId
			end)
			if occOk and isServerSeatedNow() then
				gateOpen = true
				break
			end
			task.wait(0.3)
		end
		if not gateOpen then
			pcall(function()
				occOk = seat:GetAttribute("ServerSeatOccupant") == LocalPlayer.UserId
			end)
		end
		log(("BOAT drive gate occupant=%s serverSeated=%s gateOpen=%s esperou=%ds"):format(tostring(occOk), tostring(isServerSeatedNow()), tostring(gateOpen), math.floor(os.clock() - tGate)))
		if gateOpen then
			BM.gateSeat = seat
			BM.gateAt = os.clock()
		end
	end
	-- PATCH: 2026-12-30 (revisao) recheck pos-gate: sair do barco/destruir o
	-- seat durante a espera aborta antes de qualquer tecla.
	local hG = hum()
	if not seat.Parent or not hG or not hG.Sit then
		log("BOAT drive abort pos-gate: seatParent=" .. tostring(seat.Parent ~= nil) .. " sit=" .. tostring(hG and hG.Sit))
		return false
	end
	-- PATCH: 2026-12-30 (rework) modo oficial na entrada (Piloted/Scripted !=
	-- autoridade de input; ocupante sozinho nao prova modo).
	local stGate = BM.sailing()
	log(("BOAT drive mode gate mode=%s simSpd=%s"):format(tostring(stGate and stGate.mode), tostring(stGate and stGate.speed)))

	local function sendKey(key, down)
		local kc = type(key) == "string" and Enum.KeyCode[key] or key
		if kc == nil then
			return
		end
		pcall(function()
			VirtualInputManager:SendKeyEvent(down, kc, false, game)
		end)
	end
	local steerKey = nil
	local function setSteer(key)
		if steerKey == key then
			return
		end
		if steerKey then
			sendKey(steerKey, false)
		end
		steerKey = key
		if steerKey then
			sendKey(steerKey, true)
		end
		log("BOAT drive steer=" .. tostring(steerKey))
	end
	local revDown = false
	local function setReverse(down)
		if revDown == down then
			return
		end
		revDown = down
		sendKey("S", down)
	end
	local function computeExitWP(fromPos, preferTarget)
		if not IslandDistanceFn then
			return nil
		end
		local boatSize = Vector3.new(60, 30, 180)
		if Boat.model then
			local okBB, _, bbSize = pcall(function()
				return Boat.model:GetBoundingBox()
			end)
			if okBB and typeof(bbSize) == "Vector3" then
				boatSize = bbSize
			end
		end
		-- PATCH: 2026-12-30 (rework) scoring por SEGMENTO: minimo de
		-- islandDist e maximo de rockPush ao longo do trajeto (nao so no
		-- candidato) — rocha no meio era o furo do metodo anterior.
		local bestClear, bestClearD = nil, nil
		local bestAny, bestAnyScore = nil, nil
		for i = 0, 7 do
			local ang = math.rad(i * 45)
			local cand = Vector3.new(fromPos.X + math.cos(ang) * 900, fromPos.Y, fromPos.Z + math.sin(ang) * 900)
			local dirVec = Vector3.new(cand.X - fromPos.X, 0, cand.Z - fromPos.Z)
			local segMin, pushMax = math.huge, 0
			for _, t in ipairs({ 0.25, 0.5, 0.75, 1 }) do
				local p = fromPos:Lerp(cand, t)
				local v = islandDistAt(Vector3.new(p.X, fromPos.Y, p.Z))
				if v and v < segMin then
					segMin = v
				end
				local pm = rockPushAt(p, dirVec, boatSize)
				if pm and pm > pushMax then
					pushMax = pm
				end
			end
			if segMin ~= math.huge then
				local score = segMin - pushMax * 4
				if not bestAnyScore or score > bestAnyScore then
					bestAny, bestAnyScore = cand, score
				end
				if segMin >= 750 and pushMax < 30 then
					local d = preferTarget and (cand - Vector3.new(preferTarget.X, cand.Y, preferTarget.Z)).Magnitude or 0
					if not bestClearD or d < bestClearD then
						bestClear, bestClearD = cand, d
					end
				end
			end
		end
		return bestClear or bestAny
	end
	local function segmentClear(fromPos, toPos)
		if not IslandDistanceFn then
			return true
		end
		local dist = (Vector3.new(toPos.X, 0, toPos.Z) - Vector3.new(fromPos.X, 0, fromPos.Z)).Magnitude
		local steps = math.max(1, math.ceil(dist / 400))
		for i = 1, steps - 1 do
			local p = fromPos:Lerp(toPos, i / steps)
			local v = islandDistAt(Vector3.new(p.X, fromPos.Y, p.Z))
			if v and v < 300 then
				return false
			end
		end
		return true
	end
	local dist0 = (targetPos - seat.Position).Magnitude
	local effTimeout = math.clamp(math.max(timeoutSec or 90, dist0 / 25), 120, 900)
	local startSeatPos = seat.Position
	local isl0 = islandDistAt(seat.Position)
	local routeMode = "target"
	local exitWP = nil
	if isl0 and isl0 < 800 then
		routeMode = "exit"
		exitWP = computeExitWP(seat.Position, targetPos) or targetPos
	end
	-- PATCH: 2026-12-29 seat.MaxSpeed=300 removido (inerte: Sim nao le a
	-- propriedade; teto de velocidade vem de Sim.getMaxSpeed por template).
	releaseHover()
	local boatTemplate, boatFlight = nil, nil
	if Boat.model then
		pcall(function()
			boatTemplate = Boat.model:GetAttribute("BoatTemplate")
		end)
		pcall(function()
			boatFlight = Boat.model:GetAttribute("BoatFlight")
		end)
	end
	local flyCapable = boatTemplate == "The Sentinel" or (type(boatFlight) == "number" and boatFlight > 0)
	log(("BOAT drive(seated) start seatPos=%s target=%s dist=%d timeout=%d alt=%d route=%s isl=%s"):format(tostring(seat.Position), tostring(targetPos), math.floor(dist0), effTimeout, math.floor(seat.Position.Y), routeMode, tostring(isl0 and math.floor(isl0) or -1)))
	log(("BOAT drive attrs template=%s flight=%s flyCapable=%s (MaxSpeed do seat e inerte no sistema novo; teto vem da Sim)"):format(tostring(boatTemplate), tostring(boatFlight), tostring(flyCapable)))
	sendKey("W", true)
	sendKey("LeftShift", true)
	local wDown = true
	local ok = false
	local abortHelm = false
	local lastNoclipAt = 0
	local lastTickLogAt = 0
	local lastExitAt = 0
	local lastStuckPos = seat.Position
	local lastStuckAt = os.clock()
	local unstickUntil = 0
	local unstickSide = nil
	local lastCrossY = 0
	local stuckCount = 0
	local respawnTried = false
	local lastSteerAt = 0
	local exitBlockedLogged = false
	local lastStuckDist = nil
	local peakSpd = 0
	local immobileWindows = 0
	local boostDown = true
	local lastSpdWin = 0
	local driveStartAt = os.clock()
	local lastWRepressAt = driveStartAt
	local deadline = os.clock() + effTimeout
	-- PATCH: 2026-12-30 (rework) estado do novo metodo de navegação.
	local crumbs = {}
	local lastCrumbPos = nil
	local probeAt, probeSteer, probeSteerUntil, probeState = 0, nil, 0, "off"
	local lastExitStuckCount = -1
	local sailingSt, sailingStats, sailingPrm = nil, nil, nil
	while not Run.stop and not FarmStop.stop and os.clock() < deadline do
		if not seat.Parent then
			log("BOAT drive abort: seat destroyed")
			break
		end
		if os.clock() - lastNoclipAt >= 1 then
			lastNoclipAt = os.clock()
			if Boat.model then
				applyBoatNoclip(Boat.model, true)
			end
			local cNow = char()
			if cNow then
				for _, p in ipairs(cNow:GetChildren()) do
					if p:IsA("BasePart") then
						pcall(function()
							p.CanCollide = false
						end)
					end
				end
			end
		end
		local seatPos = seat.Position
		sailingSt, sailingStats, _, sailingPrm = BM.sailing()
		if (not lastCrumbPos or (seatPos - lastCrumbPos).Magnitude > 100) and lastSpdWin > 3 then
			lastCrumbPos = seatPos
			crumbs[#crumbs + 1] = { pos = seatPos, isl = islandDistAt(seatPos), at = os.clock() }
			if #crumbs > 40 then
				table.remove(crumbs, 1)
			end
		end
		local flatDist = (Vector3.new(targetPos.X, 0, targetPos.Z) - Vector3.new(seatPos.X, 0, seatPos.Z)).Magnitude
		if flatDist <= 150 then
			ok = true
			break
		end
		local islNow = islandDistAt(seatPos)
		local currentTarget = (routeMode == "exit" and exitWP) or targetPos
		if os.clock() - lastTickLogAt >= 5 then
			lastTickLogAt = os.clock()
			-- PATCH: 2026-12-30 tick com gate/occupant/teclas p/ discriminar
			-- gate de modo x rampa x colisao no proximo log.
			local occTick = false
			pcall(function()
				occTick = seat:GetAttribute("ServerSeatOccupant") == LocalPlayer.UserId
			end)
			log(("BOAT drive tick route=%s dist=%d alt=%d moved=%d spd=%d isl=%s stuck=%d cross=%.2f wp=%s occ=%s srv=%s w=%s boost=%s steer=%s mode=%s simSpd=%s probe=%s crumbs=%d"):format(routeMode, math.floor(flatDist), math.floor(seatPos.Y), math.floor((seatPos - startSeatPos).Magnitude), math.floor(lastSpdWin), tostring(islNow and math.floor(islNow) or -1), stuckCount, lastCrossY, tostring((routeMode == "exit" and exitWP) and math.floor((exitWP - seatPos).Magnitude) or -1), tostring(occTick), tostring(isServerSeatedNow()), tostring(wDown), tostring(boostDown), tostring(steerKey), tostring(sailingSt and sailingSt.mode), tostring(sailingSt and sailingSt.speed and math.floor(sailingSt.speed)), probeState, #crumbs))
		end
		if routeMode == "target" and islNow and islNow < 400 then
			routeMode = "exit"
			exitWP = computeExitWP(seatPos, targetPos) or exitWP
			exitBlockedLogged = false
			log(("BOAT drive re-exit isl=%d (corridor closing)"):format(math.floor(islNow)))
			currentTarget = exitWP or targetPos
		end
		if routeMode == "exit" then
			if islNow and islNow >= 800 then
				if segmentClear(seatPos, targetPos) then
					routeMode = "target"
					exitWP = nil
					exitBlockedLogged = false
					log(("BOAT drive exit done isl=%d corridor clear heading to target"):format(math.floor(islNow)))
					currentTarget = targetPos
				elseif not exitBlockedLogged then
					exitBlockedLogged = true
					log(("BOAT drive exit held: corridor blocked isl=%d"):format(math.floor(islNow)))
				end
			end
			-- PATCH: 2026-12-30 (rework) commitment: so recalcula apos NOVO stuck
			-- (recalcular a cada 8s oscilava o heading e nunca saia da ilha).
			if routeMode == "exit" and stuckCount > lastExitStuckCount then
				lastExitStuckCount = stuckCount
				local wp = computeExitWP(seatPos, targetPos)
				if wp then
					log(("BOAT drive exitWP recalc stuck=%d dist=%d"):format(stuckCount, math.floor((wp - seatPos).Magnitude)))
					exitWP = wp
					currentTarget = wp
				end
			end
		end
		if os.clock() - lastStuckAt >= 8 then
			local movedWindow = (seatPos - lastStuckPos).Magnitude
			lastSpdWin = movedWindow / 8
			if lastSpdWin > peakSpd then
				peakSpd = lastSpdWin
			end
			-- PATCH: 2026-12-30 1a janela (8s) tambem conta como imobilidade
			-- (antes lastStuckDist=nil zerava o contador; 1o unstick so aos 24s).
			local noProgress = lastStuckDist == nil or flatDist >= lastStuckDist - 10
			if movedWindow < 20 and flatDist > 500 and noProgress then
				immobileWindows = immobileWindows + 1
			else
				immobileWindows = 0
			end
			local respawnedNow = false
			-- PATCH: 2026-12-30 encalhado repetido perto de ilha tambem respawna
			-- (alem de congelado no spawn): noclip cliente nao atravessa a
			-- colisao do servidor (Sim.isBlocked), entao sair da wedged = barco
			-- novo no dealer com heading limpo. Limitado a perto da ilha e 1x/drive.
			-- PATCH: 2026-12-30 (revisao) respawn por encalhe so perto do dealer
			-- (viagem+BuyBoat) e com throttle global de 10min entre drives.
			local rDl = hrp()
			local wedgedNearIsland = stuckCount >= 4 and movedWindow < 5 and islNow ~= nil and islNow < 800 and rDl ~= nil and (rDl.Position - KNOWN_BOAT_DEALER_POS).Magnitude < 3000 and os.clock() - BM.lastRespawnAt > 600
			-- PATCH: 2026-12-30 (rework) throttle global vale p/ os DOIS ramos de
			-- respawn (comprar barco repetido em falha sistemica era dreno).
			if not respawnTried and os.clock() - BM.lastRespawnAt > 600 and (((seatPos - startSeatPos).Magnitude < 50 and os.clock() - driveStartAt > 20) or wedgedNearIsland) then
				respawnTried = true
				BM.lastRespawnAt = os.clock()
				log("BOAT drive frozen/wedged at spawn — respawning boat wedged=" .. tostring(wedgedNearIsland))
				setSteer(nil)
				setReverse(false)
				sendKey("W", false)
				wDown = false
				sendKey("LeftShift", false)
				boostDown = false
				local jumpDeadline = os.clock() + 3
				while os.clock() < jumpDeadline and not Run.stop and not FarmStop.stop do
					local hh = hum()
					if hh and not hh.Sit and not isServerSeatedNow() then
						break
					end
					if hh then
						pcall(function()
							hh.Jump = true
						end)
					end
					task.wait(0.4)
				end
				local hhEnd = hum()
				if (hhEnd and hhEnd.Sit) or isServerSeatedNow() then
					log("BOAT drive respawn abort: still seated after jump-out")
				else
					Boat.model = nil
					Boat.seat = nil
					local ns = ensureBoatSeated()
					if ns and ns.Parent then
						seat = ns
						releaseHover()
						boatTemplate, boatFlight = nil, nil
						if Boat.model then
							pcall(function()
								boatTemplate = Boat.model:GetAttribute("BoatTemplate")
							end)
							pcall(function()
								boatFlight = Boat.model:GetAttribute("BoatFlight")
							end)
						end
						flyCapable = boatTemplate == "The Sentinel" or (type(boatFlight) == "number" and boatFlight > 0)
						log(("BOAT drive respawn attrs template=%s flight=%s flyCapable=%s"):format(tostring(boatTemplate), tostring(boatFlight), tostring(flyCapable)))
						startSeatPos = seat.Position
						driveStartAt = os.clock()
						lastStuckPos = seat.Position
						lastStuckDist = nil
						immobileWindows = 0
						respawnedNow = true
						local islR = islandDistAt(seat.Position)
						routeMode = (islR and islR < 800) and "exit" or "target"
						exitWP = routeMode == "exit" and computeExitWP(seat.Position, targetPos) or nil
						log(("BOAT drive respawn ok seat=%s route=%s isl=%s"):format(tostring(seat.Name), routeMode, tostring(islR and math.floor(islR) or -1)))
					else
						log("BOAT drive respawn failed: ensureBoatSeated returned nil")
						abortHelm = true
						break
					end
				end
				lastStuckAt = os.clock()
			end
			if immobileWindows >= 1 and os.clock() >= unstickUntil then
				stuckCount = stuckCount + 1
				immobileWindows = 0
				-- PATCH: 2026-12-30 re mais longa a cada ciclo (pivot do Sim a
				-- speed=0 gira o heading com o steer; insistir 8s fixos nao saia).
				unstickUntil = os.clock() + math.min(8 + stuckCount * 2, 16)
				unstickSide = lastCrossY < 0 and "A" or "D"
				log(("BOAT drive stuck #%d moved8=%d isl=%s dist=%d -> unstick reverse+steer %s"):format(stuckCount, math.floor(movedWindow), tostring(islNow and math.floor(islNow) or -1), math.floor(flatDist), tostring(unstickSide)))
			end
			-- PATCH: 2026-12-30 (revisao) pos-respawn a janela mede do seat novo,
			-- nao sobrescreve com o seatPos do barco destruido no topo da iteracao.
			if respawnedNow then
				lastStuckPos = seat.Position
				lastStuckDist = nil
			else
				lastStuckPos = seatPos
				lastStuckDist = flatDist
			end
			lastStuckAt = os.clock()
		end
		if os.clock() < unstickUntil then
			if wDown then
				sendKey("W", false)
				wDown = false
			end
			setReverse(true)
			local guidedSteer = unstickSide
			-- PATCH: 2026-12-30 (rework) re guiada ao ultimo breadcrumb limpo
			-- (popa aponta p/ ele; convencao A/D da re mantida):
			local crumbT = nil
			for ci = #crumbs, 1, -1 do
				if crumbs[ci].isl and crumbs[ci].isl >= 800 then
					crumbT = crumbs[ci].pos
					break
				end
			end
			crumbT = crumbT or (crumbs[#crumbs] and crumbs[#crumbs].pos)
			if crumbT then
				local f0 = seat.CFrame.LookVector * Vector3.new(1, 0, 1)
				local d0 = Vector3.new(seatPos.X - crumbT.X, 0, seatPos.Z - crumbT.Z)
				if f0.Magnitude > 0.01 and d0.Magnitude > 0.01 then
					local cx = f0.Unit.Z * d0.Unit.X - f0.Unit.X * d0.Unit.Z
					guidedSteer = cx < -0.12 and "A" or cx > 0.12 and "D" or nil
				end
			end
			-- PATCH: 2026-12-30 sem steer guiado, alterna o lado por ciclo
			-- (pivotar sempre pro mesmo lado mantinha a proa na pedra).
			if not guidedSteer then
				guidedSteer = (stuckCount % 2 == 0) and "A" or "D"
			end
			setSteer(guidedSteer)
		else
			setReverse(false)
			if not wDown then
				sendKey("W", true)
				wDown = true
			end
			-- PATCH: 2026-12-30 (rework) probe-first: rollout oficial de 1s so
			-- em modo Active e perto de terra; centro bloqueado => testa os
			-- lados; tudo bloqueado => unstick imediato (nao acelera na parede).
			-- PATCH: 2026-12-30 (rework review) probe so em velocidade baixa
			-- (ou muito perto de terra): rollout nao corre em cadencia fixa
			-- disputando o loop de navegacao.
			if sailingSt and sailingSt.mode == "Active" and islNow and islNow < 850 and ((sailingSt.speed and math.abs(sailingSt.speed) < 25) or islNow < 400) and os.clock() - probeAt >= 0.6 then
				probeAt = os.clock()
				local traveled0 = BM.probeTravel(0, sailingSt, sailingStats, sailingPrm)
				if traveled0 == nil then
					probeState = "unavail"
				elseif traveled0 < 8 then
					local tL = BM.probeTravel(-1, sailingSt, sailingStats, sailingPrm)
					local tR = BM.probeTravel(1, sailingSt, sailingStats, sailingPrm)
					if (tL or -1) < 5 and (tR or -1) < 5 then
						probeState = "blocked"
						unstickUntil = os.clock() + 6
						log("BOAT probe blocked ahead (rollout parado) — unstick imediato")
					else
						probeSteer = ((tR or -1) >= (tL or -1)) and "D" or "A"
						probeSteerUntil = os.clock() + 2
						probeState = "steer" .. probeSteer
					end
				else
					probeState = "clear"
					probeSteer = nil
				end
			end
			-- PATCH: 2026-12-30 (rework) boost so com booster real (template):
			-- LeftShift sem booster e inerte na Sim (Input so bind com booster).
			local wantBoost = flyCapable and (not islNow or islNow >= 1000)
			if wantBoost and not boostDown then
				sendKey("LeftShift", true)
				boostDown = true
			elseif not wantBoost and boostDown then
				sendKey("LeftShift", false)
				boostDown = false
			end
			-- PATCH: 2026-12-30 re-pressao idempotente de W nos primeiros
			-- 20s (keydown inicial pode se perder antes do predictor existir).
			if wDown and os.clock() - driveStartAt < 20 and os.clock() - lastWRepressAt >= 2 then
				lastWRepressAt = os.clock()
				sendKey("W", true)
			end
		end
		local anchor = ensureAnchor()
		anchor.CFrame = seat.CFrame * CFrame.new(0, 1, 0)
		local pivotCf = seat.CFrame
		if Boat.model then
			local okPivot, cf = pcall(function()
				return Boat.model:GetPivot()
			end)
			if okPivot and cf then
				pivotCf = cf
			end
		end
		local fwd = pivotCf.LookVector * Vector3.new(1, 0, 1)
		local dir = Vector3.new(currentTarget.X - seatPos.X, 0, currentTarget.Z - seatPos.Z)
		if os.clock() >= unstickUntil and fwd.Magnitude > 0.01 and dir.Magnitude > 0.01 then
			fwd = fwd.Unit
			dir = dir.Unit
			local crossY = fwd.Z * dir.X - fwd.X * dir.Z
			lastCrossY = crossY
			local desiredSteer = crossY < -0.12 and "D" or crossY > 0.12 and "A" or nil
			if probeSteer and os.clock() < probeSteerUntil then
				desiredSteer = probeSteer
			end
			if desiredSteer ~= steerKey then
				local nowSteer = os.clock()
				local isFlip = steerKey ~= nil and desiredSteer ~= nil and desiredSteer ~= steerKey
				if not (isFlip and nowSteer - lastSteerAt < 0.8 and math.abs(crossY) < 0.35) then
					setSteer(desiredSteer)
					lastSteerAt = nowSteer
				end
			end
		end
		task.wait(0.12)
	end
	setSteer(nil)
	setReverse(false)
	sendKey("W", false)
	sendKey("LeftShift", false)
	if not seat.Parent then
		log("BOAT drive end seat destroyed")
		logFlush()
		return false
	end
	local distEnd = (targetPos - seat.Position).Magnitude
	local moved = (seat.Position - startSeatPos).Magnitude
	log(("BOAT drive end ok=%s abortHelm=%s route=%s distEnd=%d moved=%d alt=%d seatPos=%s stop=%s"):format(tostring(ok or distEnd <= 200), tostring(abortHelm), routeMode, math.floor(distEnd), math.floor(moved), math.floor(seat.Position.Y), tostring(seat.Position), tostring(Run.stop or FarmStop.stop)))
	logFlush()
	return ok or distEnd <= 200
end

local function leaveBoat()
	releaseHover()
	local h = hum()
	if not h or not h.Sit then
		log("BOAT leaveBoat: not sitting, nothing to do")
		return
	end
	log("BOAT leaveBoat: jumping out seat=" .. tostring(h.SeatPart and h.SeatPart.Name))
	for _ = 1, 8 do
		pcall(function()
			h.Jump = true
		end)
		task.wait(0.35)
		if not h.Sit then
			break
		end
		local hh = hum()
		if not hh then
			break
		end
		h = hh
	end
	local hEnd = hum()
	log("BOAT leaveBoat end sit=" .. tostring(hEnd and hEnd.Sit))
	logFlush()
end

----------------------------------------------------------------------
-- frutas / inventário
----------------------------------------------------------------------
local function isFruitTool(t)
	if not t:IsA("Tool") then
		return false
	end
	if t.ToolTip == "Blox Fruit" then
		return true
	end
	if t:GetAttribute("OriginalName") ~= nil then
		return true
	end
	local n = string.lower(t.Name)
	return string.find(n, "fruit", 1, true) ~= nil
end

local function equippedFruit()
	local c = char()
	if not c then
		return nil
	end
	for _, t in ipairs(c:GetChildren()) do
		if isFruitTool(t) then
			return t
		end
	end
	return nil
end

local function backpackFruit()
	local bp = LocalPlayer:FindFirstChild("Backpack")
	if not bp then
		return nil
	end
	for _, t in ipairs(bp:GetChildren()) do
		if isFruitTool(t) then
			return t
		end
	end
	return nil
end

local function ensureFruitEquipped()
	local t = equippedFruit()
	if t then
		return t
	end
	local b = backpackFruit()
	if not b then
		return nil
	end
	local c, h = char(), hum()
	if c and h then
		pcall(function()
			h:EquipTool(b)
		end)
		task.wait(0.3)
	end
	t = equippedFruit()
	if not t and c then
		local bp = LocalPlayer:FindFirstChild("Backpack")
		if bp and b.Parent == bp then
			pcall(function()
				b.Parent = c
			end)
			task.wait(0.25)
			t = equippedFruit()
		end
	end
	return t
end

local CombatMode = "Auto"
local FruitClickOn = true

local function toolCategory(t)
	if not t or not t:IsA("Tool") then
		return nil
	end
	local wt = t:GetAttribute("WeaponType")
	if type(wt) == "string" and wt ~= "" then
		return wt
	end
	if t.ToolTip == "Blox Fruit" then
		return "Blox Fruit"
	end
	return nil
end

local function findToolByCategory(cat)
	if cat == "Blox Fruit" then
		return equippedFruit() or backpackFruit()
	end
	local parents = {}
	local c = char()
	if c then
		parents[#parents + 1] = c
	end
	local bp = LocalPlayer:FindFirstChild("Backpack")
	if bp then
		parents[#parents + 1] = bp
	end
	for _, parent in ipairs(parents) do
		for _, t in ipairs(parent:GetChildren()) do
			if toolCategory(t) == cat then
				return t
			end
		end
	end
	return nil
end

local function equipTool(t)
	if not t then
		return nil
	end
	local c, h = char(), hum()
	if not c or not h then
		return nil
	end
	if t.Parent == c then
		return t
	end
	pcall(function()
		h:EquipTool(t)
	end)
	task.wait(0.25)
	if t.Parent ~= c then
		pcall(function()
			t.Parent = c
		end)
		task.wait(0.2)
	end
	return t.Parent == c and t or nil
end

local function equipForCombat(needFruit)
	if needFruit or CombatMode == "Fruit" then
		return ensureFruitEquipped()
	end
	if CombatMode == "Melee" then
		return equipTool(findToolByCategory("Melee")) or ensureFruitEquipped()
	end
	if CombatMode == "Weapon" then
		return equipTool(findToolByCategory("Sword") or findToolByCategory("Gun")) or equipTool(findToolByCategory("Melee")) or ensureFruitEquipped()
	end
	return equipTool(findToolByCategory("Melee") or findToolByCategory("Sword") or findToolByCategory("Gun")) or ensureFruitEquipped()
end

local function equippedCategoryNames()
	local res = { Melee = "—", Fruit = "—", Weapon = "—" }
	local function scan(parent, suffix)
		if not parent then
			return
		end
		for _, t in ipairs(parent:GetChildren()) do
			if t:IsA("Tool") then
				local cat = toolCategory(t)
				local label = t.Name .. suffix
				if cat == "Melee" and res.Melee == "—" then
					res.Melee = label
				elseif cat == "Blox Fruit" and res.Fruit == "—" then
					res.Fruit = label
				elseif (cat == "Sword" or cat == "Gun") and res.Weapon == "—" then
					res.Weapon = label
				end
			end
		end
	end
	scan(char(), "")
	local bp = LocalPlayer:FindFirstChild("Backpack")
	scan(bp, " (mochila)")
	if res.Fruit == "—" then
		local f = equippedFruit() or backpackFruit()
		if f then
			res.Fruit = f.Name .. (f.Parent == char() and "" or " (mochila)")
		end
	end
	return res
end

local function tokenList(s)
	local out = {}
	if type(s) ~= "string" then
		return out
	end
	for tok in string.gmatch(string.lower(s), "[a-z0-9]+") do
		out[#out + 1] = tok
	end
	return out
end

local function variantOfText(s)
	if type(s) ~= "string" then
		return nil
	end
	local hasEast = false
	for _, tok in ipairs(tokenList(s)) do
		if tok == "west" or tok == "western" or string.find(tok, "west", 1, true) then
			return "West"
		end
		if tok == "east" or tok == "eastern" or (#tok > 7 and string.sub(tok, -4) == "east") then
			hasEast = true
		end
	end
	return hasEast and "East" or nil
end

local function baseKey(s)
	local parts, prev = {}, nil
	for _, tok in ipairs(tokenList(s)) do
		if tok ~= "west" and tok ~= "east" and tok ~= "western" and tok ~= "eastern" and tok ~= "fruit" and tok ~= prev then
			parts[#parts + 1] = tok
		end
		prev = tok
	end
	return table.concat(parts, " ")
end

local function toolCandidates(tool)
	local list = {}
	if not tool then
		return list
	end
	local function add(v)
		if type(v) == "string" and v ~= "" then
			list[#list + 1] = v
		end
	end
	add(tool.Name)
	add(tool:GetAttribute("OriginalName"))
	for k, v in pairs(tool:GetAttributes()) do
		if type(k) == "string" and type(v) == "string" then
			local lk = string.lower(k)
			if string.find(lk, "variant", 1, true) or lk == "fruitname" or lk == "toolname" or lk == "displayname" then
				add(v)
			end
		end
	end
	return list
end

local function toolVariant(tool)
	for _, c in ipairs(toolCandidates(tool)) do
		local v = variantOfText(c)
		if v then
			return v
		end
	end
	return nil
end

local function equippedVariantInfo(view)
	if type(view) ~= "table" then
		return nil, nil, {}
	end
	local ids = {}
	local equippedId, equippedToken
	-- PATCH: 2026-12-30 (revisão puzzle) multi-slot: cada slot pode ter sua
	-- Variant equipada; coletar todas em vez de sobrescrever token/id.
	local equippedIds, equippedTokens = {}, {}
	local function scanVariant(v)
		if type(v) ~= "table" or v.Id == nil then
			return
		end
		ids[#ids + 1] = tostring(v.Id)
		if v.Equipped == true then
			if not equippedId then
				equippedId = tostring(v.Id)
			end
			equippedIds[#equippedIds + 1] = tostring(v.Id)
			local tok = variantOfText(tostring(v.Id)) or variantOfText(tostring(v.DisplayName or v.Name or ""))
			if tok and not equippedTokens[tok] then
				equippedTokens[tok] = true
				if not equippedToken then
					equippedToken = tok
				end
			end
		end
	end
	-- PATCH: 2026-12-30 (puzzle schema) View oficial = Slots[].Variants[]
	-- (Fixtures fruit()/slotView + Draft.build iteram Slots); Variants no
	-- topo era chute antigo e nunca casava com o View do servidor.
	if type(view.Slots) == "table" then
		for _, slot in ipairs(view.Slots) do
			if type(slot) == "table" and type(slot.Variants) == "table" then
				for _, v in ipairs(slot.Variants) do
					scanVariant(v)
				end
			end
		end
	end
	if type(view.Variants) == "table" then
		for id, v in pairs(view.Variants) do
			if type(v) == "table" and v.Id == nil then
				v = { Id = id, Equipped = v.Equipped, Name = v.Name, DisplayName = v.DisplayName }
			end
			scanVariant(v)
		end
	end
	table.sort(ids)
	-- PATCH: 2026-12-30 (revisão puzzle r2) Tool pode codificar a variante
	-- (ex.: "DragonWest") quando Ids/DisplayName não têm o token.
	local token = equippedToken or variantOfText(view.Tool) or variantOfText(view.VariantId) or variantOfText(view.ToolDisplayName) or variantOfText(view.Name) or variantOfText(view.SlotId)
	local fallbackId = type(view.VariantId) == "string" and view.VariantId or nil
	return token, equippedId or fallbackId, ids, equippedIds
end

local function fruitDisplayName(tool, view)
	local base
	if type(view) == "table" and (view.ToolDisplayName or view.Name or view.Tool) then
		-- PATCH: 2026-12-30 (puzzle schema) campo oficial é ToolDisplayName
		-- (Model.build: Name = View.ToolDisplayName or GetFruitName(Tool)).
		base = tostring(view.ToolDisplayName or view.Name or view.Tool)
	elseif tool then
		base = tool.Name
	else
		base = "?"
	end
	local token, _, ids, equippedIds
	if type(view) == "table" then
		token, _, ids, equippedIds = equippedVariantInfo(view)
	end
	if not token and tool then
		token = toolVariant(tool)
	end
	if token and not variantOfText(base) then
		-- PATCH: 2026-12-30 (revisão puzzle) slots distintos podem estar em
		-- variantes distintas: mostrar todas as equipadas ("West/East").
		local dispToken = token
		if equippedIds and #equippedIds > 1 then
			local seenT, partsT = {}, {}
			for _, eid in ipairs(equippedIds) do
				local tk = variantOfText(eid)
				if tk and not seenT[tk] then
					seenT[tk] = true
					partsT[#partsT + 1] = tk
				end
			end
			if #partsT > 1 then
				dispToken = table.concat(partsT, "/")
			end
		end
		base = base .. " (" .. dispToken .. ")"
	elseif not token then
		-- PATCH: 2026-12-30 (revisão puzzle) "não detectada" só quando o View
		-- tem Variant com token West/East-like não resolvido; fruta sem
		-- variante não ganha rótulo falso (vazava até pro notify de 100%).
		local hasVariantToken = false
		if ids then
			for _, vid in ipairs(ids) do
				if variantOfText(vid) then
					hasVariantToken = true
					break
				end
			end
		end
		if hasVariantToken then
			base = base .. " (variante não detectada)"
		elseif type(view) ~= "table" then
			base = base .. " (nome físico da tool — variante liberada vem do servidor)"
		end
	end
	return base
end

local function identityDetail(tool, view)
	local parts = {}
	if tool then
		parts[#parts + 1] = ("Tool equipada (nome físico)=%s"):format(tool.Name)
		local orig = tool:GetAttribute("OriginalName")
		if orig then
			parts[#parts + 1] = ("OriginalName=%s"):format(tostring(orig))
		end
		parts[#parts + 1] = ("Variante(tool)=%s"):format(tostring(toolVariant(tool) or "não detectada"))
	end
	if type(view) == "table" then
		local token, eqId, ids, equippedIds = equippedVariantInfo(view)
		parts[#parts + 1] = ("View.Tool=%s"):format(tostring(view.Tool or "?"))
		parts[#parts + 1] = ("View.ToolDisplayName=%s"):format(tostring(view.ToolDisplayName or view.Name or "?"))
		if type(view.Slots) == "table" then
			parts[#parts + 1] = ("View.Slots=%d"):format(#view.Slots)
		end
		parts[#parts + 1] = ("View.Current=%s"):format(tostring(view.Current))
		parts[#parts + 1] = ("Variante equipada=%s"):format(tostring(token or "não detectada") .. (eqId and (" (" .. eqId .. ")") or ""))
		if equippedIds and #equippedIds > 0 then
			parts[#parts + 1] = ("Variantes equipadas=[%s]"):format(table.concat(equippedIds, ", "))
		end
		if #ids > 0 then
			parts[#parts + 1] = ("Variantes do servidor=[%s]"):format(table.concat(ids, ", "))
		end
	end
	return table.concat(parts, " | ")
end

local function diagRows(text)
	local rows = {}
	for part in string.gmatch(tostring(text), "[^|]+") do
		local t = string.gsub(part, "^%s+", "")
		if t ~= "" and #rows < 8 then
			rows[#rows + 1] = { text = t, met = false, hot = #rows == 0 }
		end
	end
	return rows
end

local function viewMatchScore(view, tool)
	if type(view) ~= "table" or not tool then
		return nil
	end
	local best
	local function upd(score)
		if not best or score > best then
			best = score
		end
	end
	for _, cand in ipairs(toolCandidates(tool)) do
		for _, vname in ipairs({ view.Tool, view.Name }) do
			if type(vname) == "string" then
				if string.lower(vname) == string.lower(cand) then
					upd(100)
				elseif baseKey(vname) ~= "" and baseKey(vname) == baseKey(cand) then
					upd(80)
				elseif string.find(string.lower(cand), string.lower(vname), 1, true) or string.find(string.lower(vname), string.lower(cand), 1, true) then
					upd(60)
				end
			end
		end
	end
	if not best then
		return nil
	end
	local tVar, vVar = toolVariant(tool), equippedVariantInfo(view)
	if tVar and vVar then
		if tVar == vVar then
			best = best + 20
		else
			best = math.max(1, best - 50)
		end
	end
	if view.Current == true then
		best = best + 5
	end
	return best
end

----------------------------------------------------------------------
-- API da AbilityProgression
----------------------------------------------------------------------
local function ap(req)
	local ok, res = pcall(function()
		return RF_Ability:InvokeServer(req)
	end)
	if not ok or type(res) ~= "table" then
		return nil
	end
	return res
end

local function readBalances()
	local shards, frags = {}, 0
	local data = LocalPlayer:FindFirstChild("Data")
	if data then
		local fs = data:FindFirstChild("FruitShards")
		if fs then
			for _, v in ipairs(fs:GetChildren()) do
				if v:IsA("IntValue") then
					shards[v.Name] = v.Value
				end
			end
		end
		local fr = data:FindFirstChild("Fragments")
		if fr and fr:IsA("IntValue") then
			frags = fr.Value
		end
	end
	return shards, frags
end

local function reqMet(r)
	if r.Met ~= nil then
		return r.Met == true
	end
	return (r.Current or 0) >= (r.Needed or 0)
end

local function reqLabel(r)
	local curN, needN = r.Current or 0, r.Needed or 0
	local cur, need = tostring(curN), tostring(needN)
	local miss = ""
	if type(curN) == "number" and type(needN) == "number" and needN > curN then
		miss = (" (faltam %s)"):format(tostring(needN - curN))
	end
	if r.Kind == "Mastery" then
		return ("Maestria da fruta  %s/%s%s"):format(cur, need, miss)
	elseif r.Kind == "Quest" then
		return ("Quest: %s  %s/%s%s"):format(tostring(r.Name or "?"), cur, need, miss)
	elseif r.Kind == "Shard" or r.Kind == "Shards" then
		return ("%s Shard  %s/%s%s"):format(tostring(r.Shard or "?"), cur, need, miss)
	elseif r.Kind == "Fragments" then
		return ("Fragmentos  %s/%s%s"):format(cur, need, miss)
	elseif r.Kind == "Material" then
		return ("Material: %s  %s/%s%s"):format(tostring(r.Name or "?"), cur, need, miss)
	elseif r.Kind == "Node" then
		return ("Upgrade anterior: %s"):format(tostring(r.Name or r.Id or "?"))
	end
	return ("%s  %s/%s%s"):format(tostring(r.Kind or "?"), cur, need, miss)
end

----------------------------------------------------------------------
-- construção de nós (usa o Model do próprio jogo; fallback próprio)
----------------------------------------------------------------------
local ShardsMod = nil
do
	local ok, mod = pcall(function()
		return require(ReplicatedStorage.Modules.AbilityProgression.Shards)
	end)
	if ok and type(mod) == "table" and type(mod.held) == "function" then
		ShardsMod = mod
	end
end

-- PATCH: 2026-12-30 (revisão puzzle) espelho de Status.isFormPurchase:
-- nível Reached de compra de Form vira "Unlocked" (ação oficial nil, sem
-- EquipLevel) e tem Requirements limpos. Query idêntica à do decompile;
-- sem ItemConfig no cliente, retorna false (comportamento anterior).
local FormPurchaseQueried = false
local ItemConfigMod = nil
local function isFormPurchase(levelId)
	if not FormPurchaseQueried then
		FormPurchaseQueried = true
		local ok, mod = pcall(function()
			return require(ReplicatedStorage.ItemConfig)
		end)
		if ok and type(mod) == "table" and type(mod.Query) == "table" and type(mod.Query.select) == "function" then
			ItemConfigMod = mod
		end
	end
	if not ItemConfigMod then
		return false
	end
	local ok, hits = pcall(ItemConfigMod.Query.select, {
		Index = { IdType = "Form" },
		Form = { TreeLevel = levelId },
	})
	return ok and type(hits) == "table" and #hits > 0
end

-- PATCH: 2026-12-30 (puzzle schema) espelho de Draft.build + Status.resolve
-- do próprio jogo (ReplicatedStorage.React.Components.AbilityTree.Model):
-- View.Slots[].Variants[].Levels[]; nível UnlocksVariant não vira nó Level
-- (carrega no nó da Variant); predecessor é Index-1 na mesma Variant;
-- Status Available respeita Unlockable do servidor quando presente;
-- Shards via Shards.held(balances, kind, Tool) com chave "Cor:Fruta".
local function buildFallbackSlots(view, shards, frags)
	local nodes = {}
	local levelById, variantById = {}, {}

	local function shardHeld(name)
		if ShardsMod then
			local ok, v = pcall(ShardsMod.held, shards, name, view.Tool)
			if ok and type(v) == "number" and v > 0 then
				return v
			end
		end
		if shards then
			if type(shards[name]) == "number" then
				return shards[name]
			end
			local fruitName = view.ToolDisplayName or view.Name
			if fruitName and type(shards[name .. ":" .. fruitName]) == "number" then
				return shards[name .. ":" .. fruitName]
			end
		end
		return 0
	end

	local function stripTool(id)
		if type(id) == "string" and view.Tool then
			local p = view.Tool .. "."
			if string.sub(id, 1, #p) == p then
				return string.sub(id, #p + 1)
			end
		end
		return id
	end

	for _, slot in ipairs(view.Slots) do
		if type(slot) == "table" and type(slot.Variants) == "table" then
			for _, v in ipairs(slot.Variants) do
				if type(v) == "table" and v.Id ~= nil then
					variantById[v.Id] = v
					for _, lv in ipairs(v.Levels or {}) do
						if type(lv) == "table" and lv.Id ~= nil then
							levelById[lv.Id] = lv
						end
					end
				end
			end
		end
	end

	-- PATCH: 2026-12-30 (revisão puzzle) SEM req Node de posse da própria
	-- Variant: o oficial não tem esse req (Status.resolveLevel) e ele travava
	-- o carrier UnlocksVariant (a posse só viria do nível que ela bloqueia).
	-- Espelho Status: req Node só quando o alvo existe no View, com dedup;
	-- EarlierIds entra marcado Earlier (informativo, não trava farm).
	local function baseReqs(lv, variant, prevList)
		local req = lv.Requires or {}
		local requirements = {}
		local seenNode = {}
		local function nodeReq(id, name, met, earlier)
			local key = tostring(id)
			if seenNode[key] then
				return
			end
			seenNode[key] = true
			requirements[#requirements + 1] = { Kind = "Node", Id = id, Name = name, Current = met and 1 or 0, Needed = 1, Met = met, Earlier = earlier or nil }
		end
		-- PATCH: 2026-12-30 (revisão puzzle r2) um req por nível com Index-1
		-- (oficial acumula u27 em todos; dedup só por id igual via nodeReq).
		for _, prevLv in ipairs(prevList or {}) do
			nodeReq(stripTool(prevLv.Id), prevLv.DisplayName or prevLv.Id, prevLv.Reached == true)
		end
		for _, id in ipairs(req.LevelIds or req.Levels or {}) do
			local target = levelById[id]
			if target then
				nodeReq(stripTool(id), target.DisplayName or id, target.Reached == true)
			end
		end
		for _, vid in ipairs(req.VariantIds or req.Variants or {}) do
			local vv = variantById[vid]
			if vv then
				nodeReq(vid, vv.DisplayName or vid, vv.Owned == true)
			end
		end
		for _, id in ipairs(req.EarlierIds or {}) do
			local target = levelById[id]
			if target then
				nodeReq(stripTool(id), target.DisplayName or id, false, true)
			end
		end
		if req.Mastery then
			requirements[#requirements + 1] = { Kind = "Mastery", Current = view.Mastery or 0, Needed = req.Mastery, Met = (view.Mastery or 0) >= req.Mastery }
		end
		for _, q in ipairs(req.Quests or {}) do
			requirements[#requirements + 1] = { Kind = "Quest", Name = q.Text, Current = q.Current or 0, Needed = q.Needed or 0, Met = (q.Current or 0) >= (q.Needed or 0) }
		end
		if req.Fragments then
			requirements[#requirements + 1] = { Kind = "Fragments", Current = frags or 0, Needed = req.Fragments, Met = (frags or 0) >= req.Fragments }
		end
		for _, m in ipairs(req.Materials or {}) do
			requirements[#requirements + 1] = { Kind = "Material", Name = m.Name, Current = m.Current or 0, Needed = m.Needed or 0, Met = (m.Current or 0) >= (m.Needed or 0) }
		end
		for name, need in pairs(req.Shards or {}) do
			if type(need) == "number" and need > 0 then
				local cur = shardHeld(name)
				requirements[#requirements + 1] = { Kind = "Shards", Shard = name, Current = cur, Needed = need, Met = cur >= need }
			end
		end
		return requirements
	end

	local function statusOf(lv, requirements)
		if lv.Reached then
			-- PATCH: 2026-12-30 (revisão puzzle) espelho Status:323-327:
			-- form purchase ⇒ "Unlocked"; Reached ⇒ Requirements limpos.
			if isFormPurchase(lv.Id) then
				return "Unlocked"
			end
			return lv.Equipped and "Equipped" or "Owned"
		end
		if lv.Unlockable ~= nil then
			return lv.Unlockable and "Available" or "Locked"
		end
		for _, r in ipairs(requirements) do
			if r.Met ~= true then
				return "Locked"
			end
		end
		return "Available"
	end

	for _, slot in ipairs(view.Slots) do
		if type(slot) == "table" and type(slot.Variants) == "table" then
			local defaultVariant = nil
			for _, v in ipairs(slot.Variants) do
				if v.Id == slot.Default then
					defaultVariant = v
					break
				end
			end
			if not defaultVariant then
				defaultVariant = slot.Variants[1]
			end
			for _, v in ipairs(slot.Variants) do
				if type(v) == "table" and v.Id ~= nil then
					local sorted = {}
					for _, lv in ipairs(v.Levels or {}) do
						if type(lv) == "table" and lv.Id ~= nil then
							sorted[#sorted + 1] = lv
						end
					end
					table.sort(sorted, function(a, b)
						return (a.Index or 0) < (b.Index or 0)
					end)
					local carrier = nil
					for _, lv in ipairs(sorted) do
						-- PATCH: 2026-12-30 (revisão puzzle) predecessor busca
						-- qualquer nível da Variant com Index-1 (Status:162-181),
						-- não só o anterior na ordem sortada.
						local prevForThis = {}
						if type(lv.Index) == "number" then
							for _, cand in ipairs(sorted) do
								if cand.Index == lv.Index - 1 then
									prevForThis[#prevForThis + 1] = cand
								end
							end
						end
						local reqs = baseReqs(lv, v, prevForThis)
						if lv.Reached then
							reqs = {}
						end
						if lv.UnlocksVariant then
							-- Draft: nível UnlocksVariant não cria nó Level;
							-- o nó da Variant carrega LevelId/Option dele.
							if carrier then
								carrier.LevelId = lv.Id
								carrier.Option = lv.Option
								carrier.Requirements = reqs
								carrier.Status = statusOf(lv, reqs)
								carrier.Index = lv.Index or carrier.Index
							else
								carrier = {
									Id = stripTool(v.Id),
									LevelId = lv.Id,
									Role = "Variant",
									Name = v.DisplayName or lv.DisplayName,
									Description = lv.Description,
									Option = lv.Option,
									Index = lv.Index or 0,
									Status = statusOf(lv, reqs),
									Requirements = reqs,
									Raw = lv.Requires or {},
									SlotId = slot.Id,
									VariantId = v.Id,
									IsRaidLocked = false,
									DisplayOnly = v.DisplayOnly == true,
								}
								nodes[#nodes + 1] = carrier
							end
						else
							nodes[#nodes + 1] = {
								Id = stripTool(lv.Id),
								LevelId = lv.Id,
								Role = "Level",
								Name = lv.DisplayName,
								Description = lv.Description,
								Option = lv.Option,
								Index = lv.Index or 0,
								Status = statusOf(lv, reqs),
								Requirements = reqs,
								Raw = lv.Requires or {},
								SlotId = slot.Id,
								VariantId = v.Id,
								IsRaidLocked = false,
								DisplayOnly = (lv.DisplayOnly == true) or (v.DisplayOnly == true),
							}
						end
					end
				end
			end
		end
	end

	return { Tool = view.Tool, Name = view.ToolDisplayName or view.Name, Mastery = view.Mastery, Nodes = nodes }
end

local function buildFallback(view, shards, frags)
	local nodes = {}
	local byId = {}
	local reached = {}

	local function shardHeld(name)
		if ShardsMod then
			local ok, v = pcall(ShardsMod.held, shards, name, view.Tool)
			if ok and type(v) == "number" and v > 0 then
				return v
			end
		end
		-- PATCH: 2026-12-30 (revisão puzzle) legado lê também a chave
		-- "Cor:Fruta", igual ao fallback Slots.
		if shards then
			if type(shards[name]) == "number" then
				return shards[name]
			end
			local fruitName = view.ToolDisplayName or view.Name
			if fruitName and type(shards[name .. ":" .. fruitName]) == "number" then
				return shards[name .. ":" .. fruitName]
			end
		end
		return 0
	end

	local function addLevel(lv)
		if type(lv) ~= "table" or lv.Id == nil or byId[lv.Id] then
			return
		end
		local req = lv.Requires or {}
		local status = "Locked"
		if lv.Reached then
			status = lv.Equipped and "Equipped" or "Owned"
		elseif lv.Unlockable ~= nil then
			-- PATCH: 2026-12-30 (revisão puzzle) legado honra Unlockable.
			status = lv.Unlockable and "Available" or "Locked"
		end
		local requirements = {}
		if req.Mastery then
			requirements[#requirements + 1] = { Kind = "Mastery", Current = view.Mastery or 0, Needed = req.Mastery, Met = (view.Mastery or 0) >= req.Mastery }
		end
		if req.Fragments then
			requirements[#requirements + 1] = { Kind = "Fragments", Current = frags or 0, Needed = req.Fragments, Met = (frags or 0) >= req.Fragments }
		end
		for name, need in pairs(req.Shards or {}) do
			local cur = shardHeld(name)
			requirements[#requirements + 1] = { Kind = "Shards", Shard = name, Current = cur, Needed = need, Met = cur >= need }
		end
		for _, m in ipairs(req.Materials or {}) do
			requirements[#requirements + 1] = { Kind = "Material", Name = m.Name, Current = m.Current or 0, Needed = m.Needed or 0, Met = (m.Current or 0) >= (m.Needed or 0) }
		end
		for _, q in ipairs(req.Quests or {}) do
			requirements[#requirements + 1] = { Kind = "Quest", Name = q.Text, Current = q.Current or 0, Needed = q.Needed or 0, Met = (q.Current or 0) >= (q.Needed or 0) }
		end
		local node = {
			Id = lv.Id,
			LevelId = lv.Id,
			Role = "Level",
			Name = lv.DisplayName,
			Description = lv.Description,
			Option = lv.Option,
			Index = lv.Index or 0,
			Status = status,
			Requirements = requirements,
			Raw = req,
			Unlockable = lv.Unlockable,
			IsRaidLocked = false,
			DisplayOnly = lv.DisplayOnly == true,
		}
		byId[lv.Id] = node
		reached[lv.Id] = lv.Reached == true
		nodes[#nodes + 1] = node
	end

	if type(view.Variants) == "table" then
		for _, v in pairs(view.Variants) do
			if type(v) == "table" and type(v.Levels) == "table" then
				for _, lv in ipairs(v.Levels) do
					addLevel(lv)
				end
			end
		end
	end
	if type(view.Levels) == "table" then
		for _, lv in pairs(view.Levels) do
			addLevel(lv)
		end
	end

	for _, n in ipairs(nodes) do
		local raw = n.Raw or {}
		local ready = n.Status == "Locked"
		local prereqIds = raw.LevelIds or raw.Levels
		if type(prereqIds) == "table" then
			for _, id in ipairs(prereqIds) do
				local ok = reached[id] == true
				n.Requirements[#n.Requirements + 1] = { Kind = "Node", Id = id, Name = id, Current = ok and 1 or 0, Needed = 1, Met = ok }
				ready = ready and ok
			end
		end
		if type(raw.VariantIds) == "table" or type(raw.Variants) == "table" then
			for _, vid in ipairs(raw.VariantIds or raw.Variants) do
				local v = view.Variants and view.Variants[vid]
				local ok = v and v.Owned == true
				n.Requirements[#n.Requirements + 1] = { Kind = "Node", Id = vid, Name = vid, Current = ok and 1 or 0, Needed = 1, Met = ok }
				ready = ready and ok
			end
		end
		if type(raw.EarlierIds) == "table" and #raw.EarlierIds > 0 then
			ready = false
		end
		-- PATCH: 2026-12-30 (revisão puzzle r2) Unlockable=false do servidor
		-- nunca é promovido a Available pelos reqs locais.
		if n.Status == "Locked" and ready and n.Unlockable ~= false then
			for _, r in ipairs(n.Requirements) do
				if not reqMet(r) then
					ready = false
					break
				end
			end
			if ready then
				n.Status = "Available"
			end
		end
	end

	table.sort(nodes, function(a, b)
		return (a.Index or 0) < (b.Index or 0)
	end)
	return { Tool = view.Tool, Name = view.Name, Mastery = view.Mastery, Nodes = nodes }
end

-- PATCH: 2026-12-30 (revisão puzzle) latch por fruta (antes: um único
-- booleano global silenciava falhas de todas as frutas seguintes).
local buildFallbackWarned = {}
local function buildModel(view, extras)
	local shards, frags = readBalances()
	if AbilityModel then
		local ok, model = pcall(AbilityModel.build, {
			View = view,
			Extras = extras or {},
			Fragments = frags,
			Shards = shards,
		})
		if ok and type(model) == "table" and type(model.Nodes) == "table" then
			local hasLevel = false
			for _, n in ipairs(model.Nodes) do
				if n.Role == "Level" then
					hasLevel = true
					break
				end
			end
			if hasLevel then
				-- PATCH: 2026-12-30 (revisão puzzle r2) modelo oficial não marca
				-- os reqs EarlierIds do jogo; anotar por LevelId a partir do
				-- View p/ o firstCandidate não bloquear o farm por eles.
				if type(view.Slots) == "table" then
					local earlierByLevel = {}
					for _, slot in ipairs(view.Slots) do
						if type(slot) == "table" and type(slot.Variants) == "table" then
							for _, v in ipairs(slot.Variants) do
								if type(v) == "table" then
									for _, lv in ipairs(v.Levels or {}) do
										local eids = type(lv) == "table" and lv.Requires and lv.Requires.EarlierIds
										if type(lv) == "table" and lv.Id ~= nil and type(eids) == "table" and #eids > 0 then
											local s = {}
											for _, eid in ipairs(eids) do
												local nid = eid
												if type(eid) == "string" and view.Tool and string.sub(eid, 1, #view.Tool + 1) == view.Tool .. "." then
													nid = string.sub(eid, #view.Tool + 2)
												end
												s[tostring(nid)] = true
											end
											earlierByLevel[lv.Id] = s
										end
									end
								end
							end
						end
					end
					for _, n in ipairs(model.Nodes) do
						local s = n.LevelId ~= nil and earlierByLevel[n.LevelId]
						if s then
							for _, r in ipairs(n.Requirements or {}) do
								if r.Kind == "Node" and r.Met == false and s[tostring(r.Id)] then
									r.Earlier = true
								end
							end
						end
					end
				end
				return model
			end
			if not buildFallbackWarned[tostring(view.Tool)] then
				buildFallbackWarned[tostring(view.Tool)] = true
				log("Puzzle: Model.build do jogo sem nós Level — usando fallback Slots. View.Tool=" .. tostring(view.Tool))
			end
		elseif not buildFallbackWarned[tostring(view.Tool)] then
			-- PATCH: 2026-12-30 (puzzle schema) motivo do fallback vai pro
			-- log uma única vez por fruta (antes: falha silenciosa).
			buildFallbackWarned[tostring(view.Tool)] = true
			log("Puzzle: Model.build do jogo falhou (" .. tostring(model) .. ") — usando fallback Slots. View.Tool=" .. tostring(view.Tool))
		end
	end
	-- PATCH: 2026-12-30 (puzzle schema) View oficial usa Slots; o fallback
	-- antigo (Variants/Levels no topo) fica só como legado p/ shape raro.
	if type(view.Slots) == "table" and #view.Slots > 0 then
		return buildFallbackSlots(view, shards, frags)
	end
	return buildFallback(view, shards, frags)
end

local function isActiveStatus(status)
	return status == "Owned" or status == "Equipped" or status == "Unlocked"
end

local function normalizedViews(res)
	local list = {}
	if type(res) ~= "table" then
		return list
	end
	local function push(key, raw)
		if type(raw) ~= "table" then
			return
		end
		if type(raw.View) == "table" then
			list[#list + 1] = { Key = key, View = raw.View, Extra = raw.Extra or raw.Extras }
		elseif raw.Tool or raw.Name then
			list[#list + 1] = { Key = key, View = raw, Extra = raw.Extras }
		end
	end
	if type(res.Views) == "table" then
		for k, v in pairs(res.Views) do
			push(k, v)
		end
	end
	if type(res.Focus) == "table" then
		push("Focus", res.Focus)
	end
	return list
end

local function hasViewsData(res)
	return #normalizedViews(res) > 0
end

local function refresh(tool)
	local res = ap({ Type = "Fruits" })
	if not res or res.Type ~= "Fruits" then
		return nil, nil, ("o servidor não respondeu à lista de frutas (Type=Fruits): %s"):format(tostring(res and (res.Error or res.Type) or "sem resposta"))
	end
	local entries = normalizedViews(res)
	local pick, pickScore, currentPick
	local seen, extra = {}, 0
	for _, entry in ipairs(entries) do
		local v = entry.View
		if #seen < 12 then
			seen[#seen + 1] = ("%s: %s/%s%s"):format(tostring(entry.Key or "?"), tostring(v.Tool or "?"), tostring(v.Name or "?"), v.Current == true and " [Current]" or "")
		else
			extra = extra + 1
		end
		if v.Current == true and not currentPick then
			currentPick = entry
		end
		local score = viewMatchScore(v, tool)
		if score and (not pickScore or score > pickScore) then
			pick, pickScore = entry, score
		end
	end
	if not pick then
		pick = currentPick
	end
	if extra > 0 then
		seen[#seen + 1] = ("... +%d frutas"):format(extra)
	end
	if not pick or not pick.View then
		local motivo = #entries == 0 and "a lista Views veio vazia (sessão da Árvore não aberta no servidor?)" or "nenhuma fruta liberada corresponde à tool equipada"
		return nil, nil, ("%s. %s | Views recebidas (%d)=[%s]"):format(motivo, identityDetail(tool, nil), #entries, table.concat(seen, "; "))
	end
	local view = pick.View
	local focus = ap({ Type = "Focus", Tool = view.Tool })
	if focus and focus.Type == "View" and focus.View and focus.View.Tool == view.Tool then
		view = focus.View
	end
	local model = buildModel(view, pick.Extra)
	if not model or type(model.Nodes) ~= "table" then
		return view, nil, "o servidor respondeu, mas o modelo de upgrades veio vazio/inválido para " .. fruitDisplayName(tool, view)
	end
	return view, model, nil
end

----------------------------------------------------------------------
-- NPC / abertura do painel
----------------------------------------------------------------------
local function findNPC()
	local folder = Workspace:FindFirstChild("NPCs")
	local m = folder and folder:FindFirstChild(CFG.NPC)
	if m then
		return m
	end
	return nil
end

local function npcRefPos()
	local m = findNPC()
	if m then
		return m:GetPivot().Position
	end
	local rsNpc = ReplicatedStorage:FindFirstChild("NPCs")
	local copy = rsNpc and rsNpc:FindFirstChild(CFG.NPC)
	if copy then
		return copy:GetPivot().Position
	end
	return nil
end

-- PATCH: 2026-12-30 (revisao3) clique em botao/label de dialogo por texto
-- exato (padrao clickDialogueAbilities) p/ o fluxo oficial do portal.
Panel.clickGuiText = function(wantLower, timeoutSec, tag)
	local t0 = os.clock()
	local lastSamples = {}
	while os.clock() - t0 < timeoutSec and not Run.stop and not FarmStop.stop do
		local pg = LocalPlayer:FindFirstChild("PlayerGui")
		local samples = {}
		local genericPos, genericName = nil, nil
		local dialoguePos, dialogueName = nil, nil
		if pg then
			for _, d in ipairs(pg:GetDescendants()) do
				if (d:IsA("TextButton") or d:IsA("TextLabel")) and d.Visible then
					local txt = tostring(d.Text or "")
					local norm = string.lower(string.gsub(txt, "%s+", ""))
					if norm == wantLower and not dialoguePos then
						local ok, pos = pcall(function()
							return d.AbsolutePosition + d.AbsoluteSize / 2
						end)
						if ok and pos then
							if not genericPos then
								genericPos, genericName = pos, d.Name
							end
							-- PATCH: 2026-12-30 (rework review) ancestral checado
							-- em TODO match ate achar o de dialogo (antes so o
							-- primeiro match era avaliado e travava a preferencia).
							local o, inDialogue = d.Parent, false
							while o do
								if string.find(string.lower(o.Name), "ialog", 1, true) then
									inDialogue = true
									break
								end
								o = o.Parent
							end
							if inDialogue then
								dialoguePos, dialogueName = pos, d.Name
								break
							end
						end
					elseif #samples < 12 and txt ~= "" and d:IsA("TextButton") then
						samples[#samples + 1] = string.sub(txt, 1, 24)
					end
				end
			end
		end
		lastSamples = samples
		local usePos, useName = dialoguePos or genericPos, dialogueName or genericName
		if usePos then
			pcall(function()
				VirtualInputManager:SendMouseButtonEvent(usePos.X, usePos.Y, 0, true, game, 1)
				task.wait(0.08)
				VirtualInputManager:SendMouseButtonEvent(usePos.X, usePos.Y, 0, false, game, 1)
			end)
			log(("SUBMARINE gui click %s ok want=%s node=%s dialogo=%s"):format(tostring(tag), wantLower, tostring(useName), tostring(dialoguePos ~= nil)))
			return true
		end
		task.wait(0.3)
	end
	log(("SUBMARINE gui click %s MISS want=%s botoes=%s"):format(tostring(tag), wantLower, table.concat(lastSamples, " | ")))
	return false
end

local function returnFromSubmerged(targetPos)
	local root0 = hrp()
	-- PATCH: 2026-12-30 (revisao) sem HRP nao e sucesso: aguarda o personagem
	-- (ate 5s) e falha fechando — LeaveAbnormally/reset ficam com o caller.
	for _ = 1, 10 do
		if root0 then
			break
		end
		task.wait(0.5)
		root0 = hrp()
	end
	if not root0 then
		return false
	end
	if root0.Position.Y > -200 then
		return true
	end
	-- PATCH: 2026-12-30 (rework2) superficie ESTAVEL: duas amostras a 1,2s
	-- acima de -200 (amostra unica Y=-1 do LeaveAbnormally era transito e o
	-- openSession loopava resetando — log 11:23:09-16). Dentro desta funcao:
	-- os 3 usos sao daqui (review: versao anterior caiu em travelSubmerged).
	local function stableSurfaced()
		for _ = 1, 2 do
			local rS = hrp()
			if not rS or rS.Position.Y <= -200 then
				return false
			end
			task.wait(1.2)
		end
		local rS = hrp()
		return rS ~= nil and rS.Position.Y > -200
	end
	-- PATCH: 2026-12-30 saida submersa espelha a entrada (travelSubmerged):
	-- decompile SubmarineTransportationController.InitializeNPC registra
	-- "Submarine Worker2" e OpenPortalMenu so roda dentro do dialogo
	-- (GetAvailableLocations -> InitiateTeleport). Sem CommF NPC o servidor
	-- nao tem sessao de dialogo e o teleporte nao sai do lugar (sintoma:
	-- preso na ilha submersa). Fallback oficial p/ preso: "LeaveAbnormally"
	-- no mesmo remote (SubmergedIslandController.RequestLeaveIslandAbnormally).
	local workerPos, workerName, workerModel = nil, "Submarine Worker2", nil
	-- PATCH: 2026-12-30 (rework2) busca por DESCENDENTES com nome generico
	-- (modelo pode nao ser filho direto / nome com espaco / streaming atrasado
	-- — log 11:23:07 workerModel=false com o jogador a 5 studs do coord).
	-- PATCH: 2026-12-30 (farm rework) identidade primeiro pelo nome EXATO
	-- registrado no cliente oficial: InitializeNPC registra
	-- "Submarine Worker2" (SubmarineTransportationController:191). A busca
	-- por substring generica vira fallback nomeado (log proprio), mantido
	-- para o caso do modelo replicar com nome decorado; o filtro Y<-100
	-- continua como reforco nas duas passagens (nunca como identidade).
	local function findWorker2()
		local seenNames = {}
		local function scanWorker(exact)
			-- PATCH: 2026-12-30 (revisão r1/r2) ipairs({nil, X}) para no
			-- primeiro nil e nunca varria o RS.NPCs; iterar por indice fixo.
			for idx = 1, 2 do
				local folder = idx == 1 and Workspace:FindFirstChild("NPCs") or ReplicatedStorage:FindFirstChild("NPCs")
				if folder then
					for _, m in ipairs(folder:GetDescendants()) do
						local hitName = exact and m.Name == "Submarine Worker2" or (not exact and string.find(string.lower(m.Name), "submarine worker", 1, true) ~= nil)
						if hitName then
							if #seenNames < 8 then
								table.insert(seenNames, m:GetFullName())
							end
							local ok, cf = pcall(function()
								return m:GetPivot()
							end)
							if ok and cf.Position.Y < -100 then
								return cf.Position, m.Name, m
							end
						end
					end
				end
			end
			return nil, nil, nil
		end
		local posX, nameX, modelX = scanWorker(true)
		if modelX then
			return posX, nameX, modelX
		end
		local posF, nameF, modelF = scanWorker(false)
		if modelF then
			log(("SUBMARINE return worker via fallback substring: %s"):format(tostring(nameF)))
			return posF, nameF, modelF
		end
		if #seenNames > 0 then
			log("SUBMARINE return candidatos worker rejeitados (Y): " .. table.concat(seenNames, ", "))
		end
		return nil, nil, nil
	end
	local wPos0, wName0, wModel0 = findWorker2()
	if wModel0 then
		workerPos, workerName, workerModel = wPos0, wName0, wModel0
	end
	if not workerPos then
		workerPos = Vector3.new(11427.92, -2156.36, 9726.24)
	end
	log(("SUBMARINE return: going to Worker2 %s pos=%s"):format(tostring(workerName), tostring(workerPos)))
	local arrivedW = moveToStepped(workerPos + Vector3.new(0, 6, 0))
	if not arrivedW then
		arrivedW = moveTo(workerPos + Vector3.new(0, 6, 0))
	end
	task.wait(0.5)
	if not workerModel then
		-- PATCH: 2026-12-30 (rework2) retry pos-chegada com espera (3 tentativas
		-- a 1s): o modelo pode replicar/carregar durante a viagem (o cliente
		-- oficial espera com WaitForChild, nao faz snapshot unico).
		for _try = 1, 3 do
			if workerModel or Run.stop or FarmStop.stop then
				break
			end
			local wPos2, wName2, wModel2 = findWorker2()
			if wModel2 then
				workerPos, workerName, workerModel = wPos2, wName2, wModel2
				log(("SUBMARINE return worker achado pos-chegada %s"):format(tostring(workerName)))
				local rWp = hrp()
				if rWp and (wPos2 - rWp.Position).Magnitude > 60 then
					moveToStepped(wPos2 + Vector3.new(0, 6, 0))
					task.wait(0.3)
				end
				break
			end
			task.wait(1)
		end
	end
	local rW = hrp()
	local distW = rW and (workerPos - rW.Position).Magnitude or 9999
	log(("SUBMARINE return worker arrived=%s dist=%d"):format(tostring(arrivedW), math.floor(distW)))
	-- PATCH: 2026-12-30 (revisao) sem chegada nao invoca dialogo/portal;
	-- qualquer falha do portal cai no LeaveAbnormally abaixo (nunca return
	-- prematuro antes dele) e stop nao dispara efeito colateral.
	if distW <= 60 and workerModel and not Run.stop and not FarmStop.stop then
		-- PATCH: 2026-12-30 (revisao3) sessao de dialogo pelo remote oficial
		-- OnTalkToNPC (DialogueController) + cliques Travel/destino na GUI
		-- p/ o controller invocar InitiateTeleport com sessao. CommF NPC
		-- sozinho retornava res=false no InitiateTeleport (log 09:38:49).
		local okTalk, errTalk = pcall(function()
			if workerModel then
				OnTalkToNPC:FireServer(workerModel)
			end
		end)
		log(("SUBMARINE return OnTalkToNPC ok=%s err=%s worker=%s"):format(tostring(okTalk), tostring(errTalk), tostring(workerName)))
		task.wait(1.2)
		local okL, locs = pcall(function()
			return RF_SubmarineTransportation:InvokeServer("GetAvailableLocations")
		end)
		log(("SUBMARINE return GetAvailableLocations ok=%s type=%s"):format(tostring(okL), tostring(type(locs))))
		if okL and type(locs) == "table" then
			local best, bestD = nil, nil
			for _, e in pairs(locs) do
				if type(e) == "table" and e.Name and e.EndLocation then
					local ep = typeof(e.EndLocation) == "CFrame" and e.EndLocation.Position or e.EndLocation
					if typeof(ep) == "Vector3" then
						local d = targetPos and (ep - targetPos).Magnitude or 0
						if not bestD or d < bestD then
							best, bestD = e, d
						end
					end
				end
			end
			if best then
				log(("SUBMARINE return destino=%s distAlvo=%d"):format(tostring(best.Name), math.floor(bestD or -1)))
				local function waitSurfaced(sec)
					local tw = 0
					repeat
						task.wait(0.3)
						tw = tw + 0.3
						local rN = hrp()
						if rN and rN.Position.Y > -200 then
							return true
						end
					until tw > sec or Run.stop or FarmStop.stop
					local rE = hrp()
					return rE ~= nil and rE.Position.Y > -200
				end
				local clickedDest = false
				if Panel.clickGuiText("travel", 6, "travel") then
					clickedDest = Panel.clickGuiText(string.lower(string.gsub(tostring(best.Name), "%s+", "")), 8, "destino")
				end
				-- PATCH: 2026-12-30 (revisao3) clique enviado != registrado:
				-- 6s de prova rapida; sem superficie, fallback direto ja aqui.
				if clickedDest and waitSurfaced(6) and stableSurfaced() then
					log("SUBMARINE return surfaced via GUI destino=" .. tostring(best.Name))
					task.wait(0.8)
					return true
				end
				if clickedDest then
					log("SUBMARINE return destino clicado sem resposta em 6s — InitiateTeleport direto")
				end
				-- PATCH: 2026-12-30 (farm rework) argumento STRING, nao a
				-- tabela: o Gateway oficial devolve `v.Name` da location
				-- escolhida (GatewayController:575 `u6 = v.Name`, retorno
				-- em :587) e so entao o controller invoca
				-- InvokeAsync("InitiateTeleport", u12)
				-- (SubmarineTransportationController:94). O retorno tambem
				-- e contrato: aceito SOMENTE se typeof(resT)=="table"
				-- (.Submarine em :100); qualquer outro valor cai no else de
				-- recusa (:114-116; -1 so escolhe o texto "stop fighting").
				-- Antes esta chamada passava a tabela `best` e ignorava resT
				-- alem do log — forma nao sustentada fora do fluxo do controller.
				local okT, resT = pcall(function()
					return RF_SubmarineTransportation:InvokeServer("InitiateTeleport", best.Name)
				end)
				-- PATCH: 2026-12-30 (revisão) erro de pcall tambem e recusa:
				-- esperar 20s de superficie num invoke que nem voltou so
				-- atrasava o LeaveAbnormally.
				local refusedT = (not okT) or typeof(resT) ~= "table"
				log(("SUBMARINE return InitiateTeleport(direto) ok=%s type=%s res=%s refused=%s destino=%s"):format(tostring(okT), tostring(type(resT)), tostring(resT), tostring(refusedT), tostring(best.Name)))
				if not refusedT and waitSurfaced(20) and stableSurfaced() then
					log("SUBMARINE return surfaced via direto destino=" .. tostring(best.Name))
					task.wait(0.8)
					return true
				end
				log("SUBMARINE return surfaced=false apos GUI+direto — LeaveAbnormally")
			else
				log("SUBMARINE return: nenhuma location utilizavel na lista — LeaveAbnormally")
			end
		else
			log("SUBMARINE return GetAvailableLocations falhou — LeaveAbnormally")
		end
	else
		-- PATCH: 2026-12-30 (revisao3) sem modelo/stop/distante: skip explicito
		-- da sequencia de dialogo (nunca logar OnTalkToNPC ok em no-op).
		log(("SUBMARINE return portal pulado distW=%d workerModel=%s stop=%s — LeaveAbnormally"):format(math.floor(distW), tostring(workerModel ~= nil), tostring(Run.stop or FarmStop.stop)))
	end
	if Run.stop or FarmStop.stop then
		return false
	end
	-- PATCH: 2026-12-30 fallback oficial de emergencia (decompile
	-- SubmergedIslandController.RequestLeaveIslandAbnormally:83-91 na
	-- instancia cf94172a "(2)" lida em 2026-12-30 — superando a citacao
	-- anterior :520-530/70-79, de outra copia do place):
	-- sem dialogo/portal o jogo expoe esta saida no mesmo remote.
	log("SUBMARINE return portal falhou — LeaveAbnormally (saida oficial de emergencia)")
	local okLv, resLv = pcall(function()
		return RF_SubmarineTransportation:InvokeServer("LeaveAbnormally")
	end)
	log(("SUBMARINE return LeaveAbnormally ok=%s res=%s"):format(tostring(okLv), tostring(resLv)))
	local t2 = 0
	repeat
		task.wait(0.3)
		t2 = t2 + 0.3
		local rN2 = hrp()
		if rN2 and rN2.Position.Y > -200 then
			break
		end
	until t2 > 10 or Run.stop or FarmStop.stop
	local rEnd2 = hrp()
	local surfaced2 = rEnd2 ~= nil and rEnd2.Position.Y > -200
	log(("SUBMARINE return LeaveAbnormally surfaced=%s Y=%s"):format(tostring(surfaced2), tostring(rEnd2 and math.floor(rEnd2.Position.Y) or -9999)))
	if surfaced2 then
		return stableSurfaced()
	end
	return false
end

local function clickDialogueAbilities()
	local pg = LocalPlayer:FindFirstChild("PlayerGui")
	if not pg then
		return false
	end
	for _, d in ipairs(pg:GetDescendants()) do
		if (d:IsA("TextButton") or d:IsA("TextLabel")) and d.Visible and string.lower(tostring(d.Text)) == "abilities" then
			local btn = d
			if d:IsA("TextLabel") and d.Parent then
				btn = d.Parent
			end
			local ok, pos = pcall(function()
				return btn.AbsolutePosition + btn.AbsoluteSize / 2
			end)
			if ok and pos then
				pcall(function()
					VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 1)
					task.wait(0.08)
					VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 1)
				end)
				return true
			end
		end
	end
	return false
end

local function openSession()
	ensureHakis("session")
	local check = ap({ Type = "Fruits" })
	if check and check.Type == "Fruits" and hasViewsData(check) then
		return true
	end

	Panel.action("Localizando NPC " .. CFG.NPC .. "...")
	local returnTried, resetTried = false, false
	local portalCycles = 0
	local npc
	for _ = 1, 20 do
		if Run.stop then
			return false
		end
		npc = findNPC()
		if npc then
			break
		end
		local ref = npcRefPos()
		local root = hrp()
		if ref and root and root.Position.Y < -200 then
			if not returnTried then
				returnTried = true
				portalCycles = portalCycles + 1
				Panel.action("Ilha subaquática detectada — voltando ao mundo normal pelo Submarine Worker2...")
				returnFromSubmerged(ref)
			elseif not resetTried then
				resetTried = true
				Panel.action("Portal de retorno falhou — resetando para voltar à superfície...")
				log("OPENSESSION submerged: portal return failed — resetting character")
				local hh = hum()
				if hh then
					pcall(function()
						hh.Health = 0
					end)
				end
				task.wait(3)
			else
				-- PATCH: 2026-12-30 (rework2) teto de ciclos de portal: antes o
				-- loop queimava 20 iteracoes x ~30s resetando em ciclo infinito.
				if portalCycles >= 3 then
					log("OPENSESSION submerged: 3 ciclos de portal sem sair — desistindo desta sessao")
					Panel.action("Não consegui sair da ilha submersa — tente de novo em alguns segundos.")
					return false
				end
				Panel.action("Ainda submerso — tentando voltar pelo portal de novo...")
				returnTried = false
			end
		elseif ref and root and (root.Position - ref).Magnitude > 45 then
			Panel.action("Viajando até " .. CFG.NPC .. "...")
			moveTo(ref + Vector3.new(0, 6, 0))
		else
			Panel.action("Aguardando o NPC " .. CFG.NPC .. " carregar...")
		end
		task.wait(1.5)
	end

	npc = findNPC()
	if npc then
		local p = npc:GetPivot().Position
		Panel.action("Aproximando do " .. CFG.NPC .. "...")
		moveTo(p + Vector3.new(0, 3, 0))
		sleepRand(0.3, 0.6)
		pcall(function()
			OnTalkToNPC:FireServer(npc)
		end)
		sleepRand(0.55, 0.9)
		-- PATCH: 2026-12-30 (rework2) fluxo oficial: opcao "Abilities" do
		-- dialogo abre a arvore (DialoguesList -> AbilityConfigurator.openLegacy);
		-- clicar antes do invoke direto reproduz a sessao que o servidor espera.
		if Panel.clickGuiText("abilities", 3, "scientist-abilities") then
			sleepRand(0.8, 1.3)
		end
	end

	Panel.action("Abrindo a Árvore de Habilidades...")
	local res = ap({ Type = "Open", Npc = CFG.NPC })
	if res and res.Type == "View" then
		return true
	end
	if res and res.Type == "Fruits" and hasViewsData(res) then
		return true
	end
	if npc and clickDialogueAbilities() then
		task.wait(1.3)
		local chk = ap({ Type = "Fruits" })
		if chk and chk.Type == "Fruits" and hasViewsData(chk) then
			return true
		end
	end
	if res and res.Error then
		log("Open: " .. tostring(res.Error))
	end
	return false
end

----------------------------------------------------------------------
-- combate / farm de mobs
----------------------------------------------------------------------
local function isEnemy(m)
	if not m or not m:IsA("Model") then
		return false
	end
	if Players:GetPlayerFromCharacter(m) then
		return false
	end
	local h = m:FindFirstChildOfClass("Humanoid")
	local root = m:FindFirstChild("HumanoidRootPart")
	if not h or not root or h.Health <= 0 then
		return false
	end
	local name = string.lower(m.Name)
	for _, bad in ipairs(BAD_MOBS) do
		if string.find(name, bad, 1, true) then
			return false
		end
	end
	return true
end

local function enemiesFolder()
	return Workspace:FindFirstChild("Enemies")
end

local function targetAlivePos(m)
	if not m or not m:IsA("Model") then
		return nil
	end
	local h = m:FindFirstChildOfClass("Humanoid")
	if h then
		if h.Health <= 0 then
			return nil
		end
		local rp = m:FindFirstChild("HumanoidRootPart")
		if rp then
			return rp.Position
		end
		local ok, cf = pcall(function()
			return m:GetPivot()
		end)
		if ok then
			return cf.Position
		end
		return nil
	end
	local hv = m:FindFirstChild("Health") or m:FindFirstChild("Health", true)
	if hv and hv:IsA("IntValue") and hv.Value > 0 then
		local ok, cf = pcall(function()
			return m:GetPivot()
		end)
		if ok then
			return cf.Position
		end
	end
	return nil
end

local TARGET_KINDS = {
	leviathan = { "leviathan" },
	seabeast = { "seabeast" },
	terrshark = { "terrorshark", "terror shark" },
	shark = { "shark" },
	ship = { "brigade", "sloop", "fishboat", "ship" },
	piranha = { "piranha" },
	crew = { "fish crew", "haunted crew", "crew" },
}

local function nameMatchesKind(nameLower, kind)
	local pats = TARGET_KINDS[kind]
	if not pats then
		return true
	end
	for _, p in ipairs(pats) do
		if string.find(nameLower, p, 1, true) then
			return true
		end
	end
	return false
end

local function isTarget(m, opts)
	if not m or not m:IsA("Model") then
		return false
	end
	if Players:GetPlayerFromCharacter(m) then
		return false
	end
	if not targetAlivePos(m) then
		return false
	end
	opts = opts or {}
	local name = string.lower(m.Name)
	if opts.matchNames then
		for _, p in ipairs(opts.matchNames) do
			if string.find(name, p, 1, true) then
				return true
			end
		end
		return false
	end
	if opts.targetKind == "seaany" then
		for _, bad in ipairs({ "boss", "raid", "leviathan" }) do
			if string.find(name, bad, 1, true) then
				return false
			end
		end
		return true
	end
	if opts.targetKind then
		return nameMatchesKind(name, opts.targetKind)
	end
	return isEnemy(m)
end

local function findTarget(opts)
	opts = opts or {}
	local root = hrp()
	if not root then
		return nil
	end
	local radius = opts.radius or CFG.ScanRadius
	local folders = {}
	local function addF(n)
		local f = Workspace:FindFirstChild(n)
		if f then
			folders[#folders + 1] = f
		end
	end
	addF("Enemies")
	if opts.sea or opts.targetKind then
		addF("SeaBeasts")
		addF("SeaEvents")
	end
	local best, bestD = nil, radius
	for _, f in ipairs(folders) do
		for _, m in ipairs(f:GetChildren()) do
			if isTarget(m, opts) then
				local pos = targetAlivePos(m)
				if pos then
					local d = (pos - root.Position).Magnitude
					if d < bestD then
						best, bestD = m, d
					end
				end
			end
		end
	end
	return best
end

local function nearestEnemy(radius)
	return findTarget({ radius = radius })
end

local function nearestSpawn(fromPos)
	local world = Workspace:FindFirstChild("_WorldOrigin")
	local spawns = world and world:FindFirstChild("EnemySpawns")
	if not spawns then
		return nil
	end
	local best, bestD
	for _, c in ipairs(spawns:GetChildren()) do
		local ok, cf = pcall(function()
			return c.CFrame
		end)
		if ok and typeof(cf) == "CFrame" then
			local d = (cf.Position - fromPos).Magnitude
			if not bestD or d < bestD then
				best, bestD = cf.Position, d
			end
		end
	end
	return best
end

local function nearestSpawnFor(fromPos, sub)
	if not sub or sub == "" then
		return nearestSpawn(fromPos)
	end
	local world = Workspace:FindFirstChild("_WorldOrigin")
	local spawns = world and world:FindFirstChild("EnemySpawns")
	if not spawns then
		return nil
	end
	local best, bestD
	local ls = string.lower(sub)
	for _, c in ipairs(spawns:GetChildren()) do
		if string.find(string.lower(c.Name), ls, 1, true) then
			local ok, cf = pcall(function()
				return c.CFrame
			end)
			if ok and typeof(cf) == "CFrame" then
				local d = (cf.Position - fromPos).Magnitude
				if not bestD or d < bestD then
					best, bestD = cf.Position, d
				end
			end
		end
	end
	return best
end

local function targetPart(m)
	local head = m:FindFirstChild("Head")
	if head then
		return head
	end
	local rp = m:FindFirstChild("HumanoidRootPart")
	if rp then
		return rp
	end
	return m:FindFirstChildWhichIsA("BasePart", true)
end

local function attackTargets(center, radius, focusModel, opts)
	local list = {}
	local seen = {}
	local function tryAdd(m)
		if #list >= CFG.MaxTargets or seen[m] then
			return
		end
		local pos = targetAlivePos(m)
		if pos and (pos - center).Magnitude <= radius then
			local part = targetPart(m)
			if part then
				seen[m] = true
				list[#list + 1] = { m, part }
			end
		end
	end
	if focusModel then
		tryAdd(focusModel)
	end
	for _, fname in ipairs({ "Enemies", "SeaBeasts", "SeaEvents" }) do
		local f = Workspace:FindFirstChild(fname)
		if f then
			for _, m in ipairs(f:GetChildren()) do
				if isTarget(m, opts) then
					tryAdd(m)
				end
				if #list >= CFG.MaxTargets then
					break
				end
			end
		end
	end
	return list
end

local function fireHit(focusModel, opts)
	local root = hrp()
	if not root then
		return false
	end
	local targets = attackTargets(root.Position, (opts and opts.hitRadius) or 45, focusModel, opts)
	if #targets == 0 then
		return false
	end
	-- PATCH: 2026-12-30 (rework) honesto: erro no FireServer = false (o burst
	-- re-engaja em vez de achar que bateu); log throttled p/ nao spammar.
	-- PATCH: 2026-12-30 (farm rework) DESVIO DOCUMENTADO, forma mantida:
	-- o cliente oficial manda RegisterAttack(duracao, combo) em
	-- CombatController:728 (`u90.Length/(SpeedMult or 1), u15` — u15 e o
	-- indice do combo, nao o alvo: incrementa/cicla em :664-668 e monta o
	-- nome da animacao em :671) e RegisterHit via coroutine com token
	-- (CombatUtil:584-589, flush :809). A forma legada FireServer(parte,
	-- fila) (:811) e o else MORTO na config embarcada: o despacho em
	-- :808-811 e por Flags.COMBAT_REMOTE_THREAD, que e true desde Flags:33
	-- sem override posterior — ou seja, a forma mantida abaixo e desvio
	-- tambem em relacao ao branch ativo, nao "uma das duas correntes".
	-- CORRECAO (revisao r2): reproduzir a forma completa NAO e impossivel —
	-- o Length sai do cache publico GetMovesetAnimCache (CombatUtil:345-347,
	-- chamado em CombatController:630) e o token e formula literal em
	-- :584 (handshake :585, flush :589), reproduzivel numa coroutine propria.
	-- Mantidos RegisterAttack(2e-09) 1-arg + RegisterHit legada por mandato
	-- do despacho (nao reproduzir sem sessao de teste em alvo) e aceite do
	-- servidor desconhecido (SSS invisivel); require/cache desses modulos
	-- em executor = [nao verificado no alvo]. O sistema seed+xor/cloneref
	-- do Banana (banana_hub.txt:31426,31439-31447) tambem nao foi importado
	-- (chave nao provada). Discriminante em alvo: log `farmUntil engage
	-- ... hp=` por burst — hp parado = envelope, nao mira.
	local okHit, errHit = pcall(function()
		RE_RegisterAttack:FireServer(2e-09)
		RE_RegisterHit:FireServer(targets[1][2], targets)
	end)
	if not okHit and os.clock() - (fireHit._lastErr or 0) > 5 then
		fireHit._lastErr = os.clock()
		log("fireHit erro: " .. tostring(errHit))
	end
	return okHit
end

local function vimClick()
	pcall(function()
		local cam = Workspace.CurrentCamera
		local vp = cam and cam.ViewportSize or Vector2.new(800, 600)
		VirtualInputManager:SendMouseButtonEvent(vp.X / 2, vp.Y / 2, 0, true, game, 1)
		task.wait(0.05)
		VirtualInputManager:SendMouseButtonEvent(vp.X / 2, vp.Y / 2, 0, false, game, 1)
	end)
end

local skillReadyMissLogged = false
local function skillReady(key)
	local pg = LocalPlayer:FindFirstChild("PlayerGui")
	local main = pg and pg:FindFirstChild("Main")
	local skills = main and main:FindFirstChild("Skills")
	local sk = skills and skills:FindFirstChild(key)
	-- PATCH: 2026-12-30 (revisão) sonda tambem o path aninhado
	-- Skills[Tool][key] do padrao Mas do Banana (banana_hub.txt:628-631):
	-- se a GUI real for aninhada, o FindFirstChild direto nunca achava o no
	-- e o gate abaixo era pulado em silencio (fallback true).
	if not sk and skills then
		for _, cont in ipairs(skills:GetChildren()) do
			local cand = cont:FindFirstChild(key)
			if cand then
				sk = cand
				break
			end
		end
	end
	if not sk then
		if not skillReadyMissLogged then
			skillReadyMissLogged = true
			-- Estrutura real da GUI de skills = [não verificado no alvo]
			-- ate este log sair; ate la o gate fica inativo (true) declarado.
			log("skillReady: no da skill nao achado em Skills[" .. tostring(key) .. "] (direto nem aninhado) — gate Title/Cooldown INATIVO neste cast")
		end
		return true
	end
	-- PATCH: 2026-12-30 (farm rework) gate Title do padrao Mas do Banana
	-- (banana_hub.txt:637-641): Title TextLabel com TextColor3.R<0.5 = skill
	-- bloqueada/cooldown na GUI. Sem Title no no, vale so o Cooldown abaixo
	-- (comportamento atual preservado).
	local title = sk:FindFirstChild("Title")
	if title and title:IsA("TextLabel") and title.TextColor3.R < 0.5 then
		return false
	end
	local cd = sk:FindFirstChild("Cooldown")
	if cd then
		if (cd.Size and cd.Size.X.Scale > 0) or (cd.AbsoluteSize and cd.AbsoluteSize.X > 0) then
			return false
		end
	end
	return true
end

local function castSkill(key)
	if not skillReady(key) then
		return false
	end
	local kc = type(key) == "string" and Enum.KeyCode[key] or key
	if kc == nil then
		return false
	end
	pcall(function()
		VirtualInputManager:SendKeyEvent(true, kc, false, game)
		task.wait(0.06)
		VirtualInputManager:SendKeyEvent(false, kc, false, game)
	end)
	return true
end

local function aimCamAt(pos)
	local cam = Workspace.CurrentCamera
	if not cam then
		return nil
	end
	local saved = cam.CFrame
	pcall(function()
		cam.CFrame = CFrame.lookAt(cam.CFrame.Position, pos)
	end)
	return saved
end

local function restoreCam(saved)
	if not saved then
		return
	end
	pcall(function()
		local cam = Workspace.CurrentCamera
		if cam then
			cam.CFrame = saved
		end
	end)
end

local SEA_ZONES = {
	Vector3.new(-21998, 35, -682),
	Vector3.new(-26780, 35, -823),
	Vector3.new(-31172, 35, -2257),
	Vector3.new(-34055, 35, -2560),
	Vector3.new(-38888, 35, -2163),
	Vector3.new(-44542, 35, -1245),
}

-- PATCH: 2026-12-30 (bringmob) achado da busca decompile+opensources+changelog:
-- o jogo NAO expoe remote de pull (decompile: 6584 LuaSourceContainer em
-- ReplicatedStorage na instancia cf94172a "(2)", contagem executada em
-- 2026-12-30 nesta sessao — superando a citacao anterior de 6573 fontes,
-- que era de outra instancia/copia; nenhum BringMob/pull;
-- RegisterHit so informa a parte atingida — CombatUtil:745/754). Todo bring
-- real dos hubs e engenharia de rede do cliente: SimulationRadius gigante
-- (bf_dnv.lua:562; Nousigi :4177) + escrever CFrame do HRP SO quando o cliente
-- e o network owner (isnetworkowner: bf_dnv.lua:552-558,589; Kaitun :891).
-- Sem ownership o servidor sobrescreve (rubberband/despawn = log 11:21).
function Bring.simRadius(force)
	if type(sethiddenproperty) ~= "function" then
		return
	end
	local now = os.clock()
	if not force and now - Bring.simAt < 0.5 then
		return
	end
	Bring.simAt = now
	pcall(function()
		sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
	end)
	pcall(function()
		sethiddenproperty(LocalPlayer, "MaximumSimulationRadius", math.huge)
	end)
end

function Bring.owns(part)
	-- true = nosso; false = sabidamente do servidor/outro; nil = nao da p/ saber
	if type(isnetworkowner) == "function" then
		local ok, r = pcall(isnetworkowner, part)
		-- PATCH: 2026-12-30 (bringmob revisao2) nil/erro cai no fallback;
		-- qualquer nao-nil segue truthiness (paridade bf_dnv.lua:554).
		if ok and r ~= nil then
			return r and true or false
		end
	end
	local ok, owner = pcall(function()
		return part:GetNetworkOwner()
	end)
	if ok and typeof(owner) == "Instance" then
		return owner == LocalPlayer
	end
	return nil
end

function Bring.hold(hrpE, humE)
	-- PATCH: 2026-12-30 (bringmob revisao) guard exige o BV ainda parented
	-- (o jogo pode remover o filho BodyVelocity); estado so e gravado depois
	-- de cada passo ter dado certo, e falha libera tudo.
	if Bring.holdPart == hrpE and Bring.holdBv and Bring.holdBv.Parent == hrpE then
		Bring.holdHum = humE or Bring.holdHum
		return true
	end
	Bring.release()
	pcall(function()
		Bring.orgWS = humE and humE.WalkSpeed or nil
		Bring.orgJP = humE and humE.JumpPower or nil
		Bring.orgCC = hrpE.CanCollide
	end)
	local okBv = pcall(function()
		local b = Instance.new("BodyVelocity")
		b.Name = "BodyVelocity"
		b.MaxForce = Vector3.new(1e9, 1e9, 1e9)
		b.Velocity = Vector3.zero
		b.Parent = hrpE
		Bring.holdPart, Bring.holdBv = hrpE, b
	end)
	if not okBv or not Bring.holdBv then
		Bring.release()
		return false
	end
	Bring.holdHum = humE
	return true
end

function Bring.bring(enemy)
	if not enemy or not enemy:IsA("Model") then
		return false
	end
	local parent = enemy.Parent
	if parent and (parent.Name == "SeaBeasts" or parent.Name == "SeaEvents") then
		return false
	end
	local humE = enemy:FindFirstChildOfClass("Humanoid")
	local hrpE = enemy:FindFirstChild("HumanoidRootPart")
	local rootP = hrp()
	if not humE or not hrpE or not rootP or humE.Health <= 0 then
		-- PATCH: 2026-12-30 (bringmob revisao) alvo morto/invalido solta o
		-- hold que ainda apontar para ele (senao fica congelado ate o deadline).
		if (hrpE and Bring.holdPart == hrpE) or (humE and Bring.holdHum == humE) then
			Bring.release()
		end
		return false
	end
	Bring.simRadius(false)
	local owned = Bring.owns(hrpE)
	if owned == false or (owned == nil and rootP.Position.Y < -100) then
		-- PATCH: 2026-12-30 (bringmob revisao) negado com hold ativo (ex.:
		-- servidor retomou o ownership no meio do burst): solta o hold antes
		-- de sair, senao o mob fica com BodyVelocity+WS0 ate o deadline.
		if Bring.holdPart == hrpE or Bring.holdHum == humE then
			Bring.release()
		end
		-- dono e o servidor (ou indeterminado submerso): escrever CFrame so
		-- causa rubberband/despawn — segue sem puxar.
		local now = os.clock()
		if now - Bring.denyAt > 10 then
			Bring.denyAt = now
			log(("bringMob negado (%s) %s — seguindo sem puxar"):format(owned == false and "owner servidor" or "owner indeterminado submerso", tostring(enemy.Name)))
		end
		return false
	end
	-- PATCH: 2026-12-30 (bringmob) hold ANTES de zerar WalkSpeed/CanCollide:
	-- o hold guarda os valores originais para restaurar no release.
	if not Bring.hold(hrpE, humE) then
		return false
	end
	pcall(function()
		humE.WalkSpeed = 0
		humE.JumpPower = 0
	end)
	pcall(function()
		hrpE.CanCollide = false
	end)
	pcall(function()
		hrpE.AssemblyLinearVelocity = Vector3.zero
		hrpE.AssemblyAngularVelocity = Vector3.zero
	end)
	local dest = Vector3.new(rootP.Position.X, hrpE.Position.Y, rootP.Position.Z)
	local dist = (dest - hrpE.Position).Magnitude
	if enemy ~= Bring.okEnemy or os.clock() - Bring.okAt > 15 then
		Bring.okEnemy, Bring.okAt = enemy, os.clock()
		log(("bringMob ok %s dist=%d owner=%s"):format(tostring(enemy.Name), math.floor(dist), tostring(owned)))
	end
	if dist > 4 and dist < 400 then
		if Bring.tween then
			pcall(function()
				Bring.tween:Cancel()
			end)
			Bring.tween = nil
		end
		local tw = TweenService:Create(hrpE, TweenInfo.new(math.clamp(dist / 300, 0.08, 0.5), Enum.EasingStyle.Linear), { CFrame = CFrame.new(dest) })
		Bring.tween = tw
		tw:Play()
	end
	return true
end

-- PATCH: 2026-12-30 (farm rework) bring em grupo mesmo-nome, ideia do
-- BringEnemy do Banana (banana_hub.txt:547-578: demais inimigos de mesmo
-- nome a <=3000 do alvo primario recebem o destino) com tres cortes
-- deliberados: (1) raio conservador de 300 studs do HRP do primario (nao
-- 3000 — a banda de tween existente e 4<dist<400, linha do Bring.bring
-- acima); (2) o gate de ownership e o MESMO tri-estado do bring individual
-- (owns(): nega owned=false e owned=nil submerso); (3) sem hold novo, sem
-- BodyVelocity/WalkSpeed=0/CanCollide nos demais — so o tween de CFrame
-- ao destino, cancelado pelo release(). O bug u34 do Banana (:524,:564-569,
-- um mob perto do alvo bloqueia os demais) e o nao-restore NAO foram
-- importados. O hold unico (holdPart/holdHum) continua sendo so do alvo
-- primario, via Bring.bring.
-- PATCH: 2026-12-30 (revisão) raio 300 = exemplo provisorio de
-- ANALISE-FARM-BANANA sem denominador empirico (o Banana mede mob-primario
-- <=3000 em :545-554); sao DUAS metricas distintas: candidato a <=300 do
-- HRP do primario (:4014) e destino na banda 4<dist<400 ate o HRP do
-- jogador (:4018-4019, mesma formula do bring primario). Ajustar so com
-- log de distancias reais.
function Bring.bringGroup(enemy)
	if not enemy or not enemy:IsA("Model") then
		return 0
	end
	local rootP = hrp()
	local primHrpe = enemy:FindFirstChild("HumanoidRootPart")
	if not rootP or not primHrpe then
		return 0
	end
	local folder = Workspace:FindFirstChild("Enemies")
	if not folder then
		return 0
	end
	local primPos = primHrpe.Position
	local pulledSet = {}
	-- PATCH: 2026-12-30 (farm rework/revisão) poda tweens concluidos/
	-- cancelados/quebrados: o burst chama bringGroup por iteracao e o mapa
	-- so era limpo no release() (troca de alvo) — farm longo no mesmo pacote
	-- acumularia refs mortas. Leitura de PlaybackState com pcall (tween
	-- destruido nao pode abortar o burst; o chamador nao tem pcall).
	if Bring.groupTweens then
		for hrpK, tw0 in pairs(Bring.groupTweens) do
			local okPs, st0 = pcall(function()
				return tw0.PlaybackState
			end)
			if not okPs or st0 == Enum.PlaybackState.Completed or st0 == Enum.PlaybackState.Cancelled then
				Bring.groupTweens[hrpK] = nil
			end
		end
	end
	for _, m in ipairs(folder:GetChildren()) do
		if m ~= enemy and m.Name == enemy.Name and m:IsA("Model") then
			local humM = m:FindFirstChildOfClass("Humanoid")
			local hrpM = m:FindFirstChild("HumanoidRootPart")
			if humM and hrpM and humM.Health > 0 and (primPos - hrpM.Position).Magnitude <= 300 then
				local ownedM = Bring.owns(hrpM)
				if ownedM ~= false and not (ownedM == nil and rootP.Position.Y < -100) then
					local destM = Vector3.new(rootP.Position.X, hrpM.Position.Y, rootP.Position.Z)
					local distM = (destM - hrpM.Position).Magnitude
					if distM > 4 and distM < 400 then
						-- PATCH: 2026-12-30 (revisão) um tween vivo por mob:
						-- o burst (0,13-0,21s) e mais rapido que o tween
						-- (ate 0,5s); criar outro sem cancelar disputava o
						-- CFrame (snap-back p/ destino velho). Espelha o
						-- primario (:3958-3963): cancela o anterior do mob.
						Bring.groupTweens = Bring.groupTweens or {}
						local prevTw = Bring.groupTweens[hrpM]
						if prevTw then
							pcall(function()
								prevTw:Cancel()
							end)
						end
						local twM = TweenService:Create(hrpM, TweenInfo.new(math.clamp(distM / 300, 0.08, 0.5), Enum.EasingStyle.Linear), { CFrame = CFrame.new(destM) })
						Bring.groupTweens[hrpM] = twM
						twM:Play()
						pulledSet[m] = true
					end
				end
			end
		end
	end
	-- PATCH: 2026-12-30 (revisão) n= conta mobs DISTINTOS puxados nesta
	-- chamada (conjunto), nao criacoes de tween — o log anterior inflava
	-- o discriminante proposto no relatorio.
	local pulled = 0
	for _ in pairs(pulledSet) do
		pulled = pulled + 1
	end
	if pulled > 0 then
		local nowG = os.clock()
		if nowG - (Bring.grpAt or 0) > 15 then
			Bring.grpAt = nowG
			log(("bringMob grupo %s n=%d (raio 300 do primario)"):format(tostring(enemy.Name), pulled))
		end
	end
	return pulled
end

local function otherSpawnForMob(fromPos, mobName)
	local ml = string.lower(mobName or "")
	if ml == "" then
		return nil
	end
	local world = Workspace:FindFirstChild("_WorldOrigin")
	local spawns = world and world:FindFirstChild("EnemySpawns")
	if not spawns then
		return nil
	end
	local best, bestD = nil, nil
	for _, c in ipairs(spawns:GetChildren()) do
		local base = string.lower(string.gsub(c.Name, "%s*%[Lv%.%s*%d+%]", ""))
		if base == ml then
			local ok, cf = pcall(function()
				return c.CFrame
			end)
			if ok and typeof(cf) == "CFrame" then
				local d = (cf.Position - fromPos).Magnitude
				if d > 80 and (not bestD or d < bestD) then
					best, bestD = cf.Position, d
				end
			end
		end
	end
	return best
end

local function farmUntil(check, label, opts)
	opts = opts or {}
	local deadline = os.clock() + (opts.maxTime or 300)
	local lastCheck = 0
	local lastNoEnemy = 0
	local seaIdx, seaNextAt = 0, 0
	local boatTried = false
	local lastSpawnSwapAt = 0
	-- PATCH: 2026-12-30 hoverY estavel por engajamento (antes re-sorteado a
	-- cada iteracao externa, forcando moveTo a cada burst).
	local hoverEnemy, hoverYStable = nil, nil
	local descendFails = 0
	local stuckPos, stuckAt = nil, 0
	local antiPinLastAt = 0
	-- PATCH: 2026-12-30 (bringmob) SimulationRadius ativo antes do 1o alvo.
	if opts.bringMob then
		Bring.simRadius(true)
	end

	while not Run.stop and not FarmStop.stop do
		if os.clock() > deadline then
			releaseHover()
			return false, "timeout"
		end
		if not alive() then
			-- PATCH: 2026-12-30 (rework) morte zera o engajamento (hoverEnemy
			-- velho nao pode guiar o burst pos-respawn).
			hoverEnemy = nil
			-- PATCH: 2026-12-30 (bringmob revisao) morte durante hold/hover:
			-- solta anchor e BodyVelocity antes do respawn.
			releaseHover()
			Panel.action("Aguardando renascer...")
			task.wait(1.5)
			continue
		end
		if os.clock() - lastCheck >= (opts.checkEvery or 5) then
			lastCheck = os.clock()
			if check and check() then
				releaseHover()
				return true
			end
		end

		local root = hrp()
		local enemy = findTarget({
			radius = opts.radius or CFG.ScanRadius,
			targetKind = opts.targetKind,
			matchNames = opts.matchNames,
			sea = opts.sea,
		})
		-- PATCH: 2026-12-30 (revisao4) catch de "pinado dentro da geometria"
		-- (video 35s: preso em canto de parede, quest 0/8 sem matar): HRP
		-- parado >6s COM inimigo no alcance E embutido em part solida do
		-- mapa (exclui parts da personagem e do inimigo) => solta e volta ao spawn.
		-- Hover legitimo parado nao esta embutido, nao dispara.
		do
			local rNow = hrp()
			if rNow then
				if not stuckPos or (rNow.Position - stuckPos).Magnitude > 8 then
					stuckPos, stuckAt = rNow.Position, os.clock()
				elseif enemy and os.clock() - stuckAt > 6 then
					local chEmb = char()
					local embedded = false
					local okEmb, parts = pcall(function()
						return Workspace:GetPartsInPart(Region3.new(rNow.Position - Vector3.new(3, 3, 3), rNow.Position + Vector3.new(3, 3, 3)), {})
					end)
					if okEmb and parts then
						-- PATCH: 2026-12-30 (revisao4) so conta part que CONTEM o
						-- centro do HRP (OBB), nao qualquer solida na caixa +-3:
						-- hover indoor legitimo perto de teto nao e pin.
						for _, p in ipairs(parts) do
							if p:IsA("BasePart") and p.ClassName ~= "Terrain" and p.CanCollide and not (chEmb and p:IsDescendantOf(chEmb)) and not (enemy and p:IsDescendantOf(enemy)) then
								local rel = p.CFrame:PointToObjectSpace(rNow.Position)
								local hs = p.Size / 2
								if math.abs(rel.X) <= hs.X and math.abs(rel.Y) <= hs.Y and math.abs(rel.Z) <= hs.Z then
									embedded = true
									break
								end
							end
						end
					end
					if embedded and os.clock() - antiPinLastAt > 30 then
						antiPinLastAt = os.clock()
						log("farmUntil pinado em geometria — reposicionando ao spawn")
						releaseHover()
						local rp = opts.huntPos or targetAlivePos(enemy) or rNow.Position
						if rp.Y < -100 then
							moveToStepped(rp + Vector3.new(0, 12, 0))
						else
							moveTo(rp + Vector3.new(0, 12, 0))
						end
						stuckPos, stuckAt = nil, 0
					else
						-- reavalia so apos novo intervalo (sem custo por iteracao)
						stuckAt = os.clock()
					end
				end
			end
		end
		if not enemy then
			-- PATCH: 2026-12-30 (bringmob) sem alvo: solta o hold do mob
			-- anterior (nao deixa mob congelado quando perde o alvo).
			Bring.release()
			if opts.sea then
				if opts.boat and not boatTried then
					boatTried = true
					local seatOk = ensureBoatSeated()
					log("BOAT farmUntil ensure result seat=" .. tostring(seatOk and seatOk.Name) .. " sit=" .. tostring(hum() and hum().Sit))
					if seatOk then
						Panel.action(label .. " · barco pronto — caçando embarcado...")
					else
						Panel.action(label .. " · sem barco utilizável — caçando voando (fallback)...")
					end
				end
				if os.clock() >= seaNextAt then
					seaIdx = seaIdx % #SEA_ZONES + 1
					Panel.action(label .. (" · caçando no mar (zona de perigo %d/%d)..."):format(seaIdx, #SEA_ZONES))
					local hNow = hum()
					if hNow and hNow.Sit and Boat.seat then
						driveBoatTo(SEA_ZONES[seaIdx], 90)
					else
						moveTo(SEA_ZONES[seaIdx] + Vector3.new(0, 90, 0))
						holdPosition(CFrame.new(SEA_ZONES[seaIdx] + Vector3.new(0, 90, 0)))
					end
					seaNextAt = os.clock() + 2
				end
				task.wait(0.6)
				continue
			end
			if os.clock() - lastNoEnemy > 1.2 then
				lastNoEnemy = os.clock()
				Panel.action(label .. " · procurando inimigos...")
				local spawn
				if opts.huntPos then
					spawn = opts.huntPos
					-- PATCH: 2026-12-30 (rework) troca de spawn alternado no max
					-- 1x/20s (acabou o ping-pong huntPos<->outro a cada ~1,2s).
					if opts.matchNames and (opts.huntPos - root.Position).Magnitude <= 80 and os.clock() - lastSpawnSwapAt > 20 then
						lastSpawnSwapAt = os.clock()
						spawn = otherSpawnForMob(root.Position, opts.matchNames[1]) or opts.huntPos
					end
				elseif opts.matchNames then
					spawn = nearestSpawnFor(root.Position, opts.matchNames[1]) or nearestSpawn(root.Position)
				else
					spawn = nearestSpawn(root.Position)
				end
				-- PATCH: 2026-12-30 (revisao2) needSubmerged so com jogador LONGE
				-- no XZ do spawn (>6000): perto no XZ mas acima de Y=-100 (camada
				-- de transito) desce pelo ramo abaixo em vez de re-travel portal
				-- em loop (log 09:32:10).
				local xzRef = opts.huntPos or spawn
				if spawn and spawn.Y < -100 and root.Position.Y > -100 and (Vector3.new(xzRef.X, 0, xzRef.Z) - Vector3.new(root.Position.X, 0, root.Position.Z)).Magnitude > 6000 then
					Panel.action(label .. " · spawn submerso mas jogador fora da ilha — nao entrando na agua...")
					if opts.huntPos then
						releaseHover()
						return false, "needSubmerged"
					end
				elseif spawn and (spawn - root.Position).Magnitude > 60 then
					local descendOk
					if root.Position.Y < -100 then
						descendOk = moveToStepped(spawn + Vector3.new(0, 12, 0))
					else
						descendOk = moveTo(spawn + Vector3.new(0, 12, 0))
					end
					-- PATCH: 2026-12-30 (revisao2) 3 descidas falhas ao spawn
					-- submerso => volta ao portal (needSubmerged) em vez de
					-- insistir na descida a cada ~1,2s ate o deadline.
					if spawn.Y < -100 then
						if descendOk then
							descendFails = 0
						else
							descendFails = descendFails + 1
						end
						if descendFails >= 3 and opts.huntPos then
							-- PATCH: 2026-12-30 (rework2) ja no interior (Y<-1000):
							-- portal nao resolve nada — reseta e segue cacando
							-- (o loop de 2s do log 11:20-11:21).
							local rDeep = hrp()
							if rDeep and rDeep.Position.Y < -1000 then
								descendFails = 0
							else
								releaseHover()
								return false, "needSubmerged"
							end
						end
					end
				end
			end
			task.wait(0.5)
			continue
		end

		if opts.needFruit then
			ensureFruitEquipped()
		elseif opts.useMode then
			equipForCombat(false)
		elseif not opts.keepWeapon then
			ensureFruitEquipped()
		end

		local humNow = hum()
		if humNow and humNow.Sit then
			leaveBoat()
		end
		local enginePart = enemy:FindFirstChild("Engine")
		local epos = (enginePart and enginePart.Position) or targetAlivePos(enemy)
		if not epos then
			task.wait(0.1)
			continue
		end
		if enemy ~= hoverEnemy then
			hoverEnemy = enemy
			-- PATCH: 2026-12-30 (bringmob) troca de alvo: solta o hold do
			-- mob anterior antes de engajar o novo.
			Bring.release()
			-- PATCH: 2026-12-30 (rework2) diagnostico de engage no log:
			-- hp/dist por inimigo novo (discrimina morte vs despawn/leash).
			do
				local hpNow = nil
				pcall(function()
					local hE = enemy:FindFirstChildOfClass("Humanoid")
					hpNow = hE and hE.Health
				end)
				log(("farmUntil engage %s hp=%s dist=%d"):format(enemy.Name, tostring(hpNow and math.floor(hpNow)), math.floor((epos - root.Position).Magnitude)))
			end
			hoverYStable = CFG.Hover + rand(0, 4)
			if opts.hoverY then
				hoverYStable = opts.hoverY + rand(0, 6)
			else
				local parentName = enemy.Parent and enemy.Parent.Name or ""
				if parentName == "SeaBeasts" or parentName == "SeaEvents" or not enemy:FindFirstChildOfClass("Humanoid") then
					hoverYStable = 30 + rand(0, 6)
				else
					-- PATCH: 2026-12-30 (farm rework/revisão) altura de hover por
					-- tool EQUIPADA (o equip ja rodou em needFruit/useMode
					-- acima). HIBRIDO declarado, nao mapa unico do Banana: os
					-- offsets dele sao por MODO+estado com Ys conflitantes
					-- (Kill fruta30/resto10 :281-284; Kill2 fruta30/resto
					-- (10,8) :316-319; Sword dedicado 30 :372-373; Mas fruta
					-- <=HealthM 20 :401-402, melee senao 30 :424-425; Masgun
					-- gun <=HealthM (35,8) :440-441, melee senao 30 :463-464).
					-- Adotado: fruta 30 (Kill:282), sword 30 (modo dedicado
					-- :373), gun 35 (Masgun:441 — INFERENCIA, sem regra geral
					-- de gun no Banana), melee 10 (loop generico :284). O
					-- jitter rand somado e herdado do _core, nao do Banana.
					-- So o Y foi adotado: a geometria horizontal do
					-- hoverCFrame (6 studs atras + lookAt) e a provada em alvo
					-- e fica intacta, assim como chegada/anti-stuck/snap.
					-- Categoria desconhecida mantem o default CFG.Hover.
					-- Fruta testada por isFruitTool PRIMEIRO: toolCategory
					-- devolve WeaponType verbatim antes de ToolTip, o que
					-- tornava o ramo fruta morto p/ fruta com WeaponType.
					local eqTool = char() and char():FindFirstChildOfClass("Tool") or nil
					local eqCat = nil
					if eqTool and isFruitTool(eqTool) then
						eqCat = "Blox Fruit"
					else
						eqCat = eqTool and toolCategory(eqTool) or nil
					end
					if eqCat == "Blox Fruit" then
						hoverYStable = 30 + rand(0, 6)
					elseif eqCat == "Gun" then
						hoverYStable = 35 + rand(0, 6)
					elseif eqCat == "Sword" then
						hoverYStable = 30 + rand(0, 6)
					elseif eqCat == "Melee" then
						hoverYStable = 10 + rand(0, 4)
					end
				end
			end
		end
		local hoverY = hoverYStable
		local hoverCf = hoverCFrame(epos, root.Position, hoverY)
		if (hoverCf.Position - root.Position).Magnitude > 7 then
			Panel.action(label .. " · voando até " .. enemy.Name)
			if root.Position.Y < -100 then
				moveToStepped(hoverCf.Position)
			else
				moveTo(hoverCf.Position)
			end
		end
		-- PATCH: 2026-12-30 (revisao) hoverCf recalculado pos-voo: o inimigo
		-- pode ter andado durante o moveTo; hold no ponto velho pinava errado.
		local engNow = enemy:FindFirstChild("Engine")
		local eposNow = (engNow and engNow.Position) or targetAlivePos(enemy)
		local rootNow = hrp()
		if eposNow and rootNow then
			hoverCf = hoverCFrame(eposNow, rootNow.Position, hoverY)
		end
		-- PATCH: 2026-12-30 (rework2) viagem abortou longe (stall/surfaced):
		-- nao burst no ar — re-engaja no proximo ciclo externo.
		local rCheck = hrp()
		if rCheck and (hoverCf.Position - rCheck.Position).Magnitude > 30 then
			task.wait(0.15)
			continue
		end
		-- PATCH: 2026-12-30 hold antes de dormir (antes: sleepRand com
		-- Moving=false e HoverHold=false -> queda visivel a cada burst).
		holdPosition(hoverCf)
		sleepRand(0.05, 0.16)

		local burstEnd = os.clock() + (opts.burst or 1.4)
		local savedCam = FruitClickOn and aimCamAt(epos) or nil
		while os.clock() < burstEnd and not Run.stop and not FarmStop.stop and alive() do
			if not enemy.Parent then
				break
			end
			local epos2 = targetAlivePos(enemy)
			local eng2 = enemy:FindFirstChild("Engine")
			if eng2 then
				epos2 = eng2.Position
			end
			if not epos2 then
				break
			end
			local r2 = hrp()
			if r2 then
				local cf2 = hoverCFrame(epos2, r2.Position, hoverY)
				local a = ensureAnchor()
				-- PATCH: 2026-12-30 deadband de 2 studs no re-pin do burst
				-- (antes teleportava Anchor+HRP a cada hit, sem amortecer).
				if (cf2.Position - a.CFrame.Position).Magnitude > 2 then
					a.CFrame = cf2
					r2.CFrame = cf2
				end
			end
			-- PATCH: 2026-12-30 (bringmob) quem decide e o ownership do HRP
			-- (Bring.bring): owned=true funciona submerso; owned=false ou
			-- indeterminado submerso sao negados la dentro. A regra por
			-- profundidade do rework2 saiu.
			if opts.bringMob then
				Bring.bring(enemy)
				-- PATCH: 2026-12-30 (farm rework) pacote mesmo-nome junto:
				-- o primario fica no hold provado; os demais (raio 300,
				-- owns tri-estado) so recebem o tween — ver Bring.bringGroup.
				Bring.bringGroup(enemy)
			end
			if not fireHit(enemy, opts) then
				break
			end
			if FruitClickOn then
				aimCamAt(epos2)
				vimClick()
			end
			if opts.allSkills then
				if FruitClickOn then
					aimCamAt(epos2)
				end
				for _, k in ipairs(SKILL_KEYS) do
					castSkill(k)
				end
			elseif opts.castSkills and math.random() < CFG.SkillChance then
				if FruitClickOn then
					aimCamAt(epos2)
				end
				castSkill(SKILL_KEYS[math.random(#SKILL_KEYS)])
			end
			task.wait(rand(CFG.HitMin, CFG.HitMax))
			humanPause()
		end
		restoreCam(savedCam)
	end
	releaseHover()
	return false, "stopped"
end

----------------------------------------------------------------------
-- requisitos / seleção de alvo
----------------------------------------------------------------------
local function isLevelNode(n)
	return (n.Role == "Level" or n.LevelId ~= nil) and not n.DisplayOnly and not n.IsRaidLocked
end

local function findReqState(model, levelId, kind, name)
	if not model then
		return nil
	end
	for _, n in ipairs(model.Nodes) do
		if n.LevelId == levelId then
			for _, r in ipairs(n.Requirements or {}) do
				if r.Kind == kind and (name == nil or r.Name == name or r.Shard == name or r.Id == name) then
					return r
				end
			end
		end
	end
	return nil
end

local function nodeReached(model, levelId)
	if not model then
		return false
	end
	for _, n in ipairs(model.Nodes) do
		if n.LevelId == levelId then
			return isActiveStatus(n.Status)
		end
	end
	return false
end

local function requirementsMet(n)
	for _, r in ipairs(n.Requirements or {}) do
		if not reqMet(r) then
			return false
		end
	end
	return true
end

local function firstCandidate(model)
	local bestFarm, bestMat
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) and not isActiveStatus(n.Status) then
			local blocked = false
			local farmable, material
			for _, r in ipairs(n.Requirements or {}) do
				if not reqMet(r) then
					-- PATCH: 2026-12-30 (revisão puzzle) Node "Earlier"
					-- (EarlierIds do oficial, sempre Met=false) é informativo:
					-- não trava o farm dos demais reqs deste nó.
					if r.Kind == "Node" then
						if not r.Earlier then
							blocked = true
							break
						end
					elseif r.Kind == "Quest" or r.Kind == "Mastery" then
						farmable = farmable or r
					else
						material = material or r
					end
				end
			end
			if not blocked then
				if farmable and not bestFarm then
					bestFarm = { n = n, req = farmable }
				end
				if material and not bestMat then
					bestMat = { n = n, req = material }
				end
			end
		end
	end
	if bestFarm then
		return bestFarm.n, bestFarm.req, "farm"
	end
	if bestMat then
		return bestMat.n, bestMat.req, "material"
	end
end

local function availableNode(model)
	-- PATCH: 2026-12-30 (revisão puzzle) Available é suficiente p/ UnlockLevel
	-- (Status oficial: Available = Unlockable do servidor quando presente,
	-- sem gate local de reqs; gate local anulava o sinal do servidor).
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) and n.Status == "Available" then
			return n
		end
	end
	return nil
end

local function levelStatus(model, levelId)
	if not model then
		return nil
	end
	for _, n in ipairs(model.Nodes) do
		if n.LevelId == levelId then
			return n.Status
		end
	end
	return nil
end

-- PATCH: 2026-12-30 (puzzle equip) Status.resolve: Owned -> ação "Equip"
-- (inclusive Option="Evolve"). Antes, Owned era tratado como "pronto" e
-- ficava sem equipar para sempre; o equip imediato pós-UnlockLevel também
-- era cego (sem refresh). Agora equip é verificado no próximo refresh.
local function equipCandidate(model)
	for _, n in ipairs(model.Nodes) do
		if n.Role == "Level" and n.LevelId ~= nil and n.Status == "Owned" and not n.DisplayOnly and not n.IsRaidLocked then
			return n
		end
	end
	return nil
end

local function countLevels(model)
	local doneN, totalN = 0, 0
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) then
			totalN = totalN + 1
			if isActiveStatus(n.Status) then
				doneN = doneN + 1
			end
		end
	end
	return doneN, totalN
end

local function unmetList(node)
	local parts = {}
	for _, r in ipairs(node.Requirements or {}) do
		if not reqMet(r) then
			if r.Kind == "Node" then
				parts[#parts + 1] = ("upgrade anterior não concluído: %s"):format(tostring(r.Name or r.Id or "?"))
			else
				parts[#parts + 1] = reqLabel(r)
			end
		end
	end
	return parts
end

local function modelDiagnostic(model, view, tool)
	local idTxt = identityDetail(tool, view)
	local doneN, totalN = 0, 0
	if model then
		doneN, totalN = countLevels(model)
	end
	if not model or totalN == 0 then
		return ("0 habilidades retornadas para %s. %s. Causas prováveis: View sem Slots[].Variants[].Levels para esta variante; sessão aberta para outra fruta/variante (Focus errado); servidor ainda não liberou a árvore para esta conta."):format(fruitDisplayName(tool, view), idTxt)
	end
	-- PATCH: 2026-12-30 (revisão puzzle r2) mesmo gate do anúncio de 100%:
	-- done>=total com Level Owned pendente NÃO é 100%, é "falta equipar".
	local pendEquip = equipCandidate(model)
	if doneN >= totalN and pendEquip then
		return ("Progresso %d/%d. Todos desbloqueados, falta equipar: %s (%s). %s"):format(doneN, totalN, tostring(pendEquip.Name or pendEquip.LevelId), tostring(pendEquip.LevelId), idTxt)
	end
	if doneN >= totalN then
		return ("%s já está 100%% (%d/%d). %s"):format(fruitDisplayName(tool, view), doneN, totalN, idTxt)
	end
	local cand = firstCandidate(model)
	if cand then
		local miss = table.concat(unmetList(cand), "; ")
		return ("Progresso %d/%d. Próximo upgrade: %s (%s) — falta: %s. %s"):format(doneN, totalN, tostring(cand.Name or cand.LevelId), tostring(cand.LevelId), miss ~= "" and miss or "?", idTxt)
	end
	local blocked
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) and not isActiveStatus(n.Status) then
			if not blocked or (n.Index or 999) < (blocked.Index or 999) then
				blocked = n
			end
		end
	end
	if blocked then
		local miss = table.concat(unmetList(blocked), "; ")
		return ("Progresso %d/%d. Upgrade travado: %s (%s) — falta: %s. %s"):format(doneN, totalN, tostring(blocked.Name or blocked.LevelId), tostring(blocked.LevelId), miss ~= "" and miss or "requisito anterior não concluído", idTxt)
	end
	return ("Progresso %d/%d, mas nenhum upgrade pendente identificado no modelo. %s"):format(doneN, totalN, idTxt)
end

function Panel:UpdateModel(model, view)
	self:Build()
	local doneN, totalN = countLevels(model)
	self:SetProgress(doneN, totalN)

	-- escolhe o nó em foco (menor Index ainda não ativo)
	local focusNode
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) and not isActiveStatus(n.Status) then
			if not focusNode or (n.Index or 999) < (focusNode.Index or 999) then
				focusNode = n
			end
		end
	end

	if view then
		local disp = fruitDisplayName(nil, view)
		if not variantOfText(disp) and focusNode then
			local vt = variantOfText(tostring(focusNode.VariantId or (focusNode.Raw and focusNode.Raw.VariantId) or ""))
			if vt then
				disp = string.gsub(disp, " %(variante não detectada%)$", "") .. " (" .. vt .. ")"
			end
		end
		self:SetFruit(disp, UI.PlayerLevel)
	end

	local rows = {}
	local function addRow(text, met, hot)
		if #rows < 10 then
			rows[#rows + 1] = { text = text, met = met, hot = hot }
		end
	end

	if totalN == 0 then
		local token, eqId, ids = equippedVariantInfo(view)
		addRow("Nenhuma habilidade retornada para esta fruta/variante", false, true)
		addRow(("View.Tool=%s · View.Name=%s · Current=%s"):format(tostring(view and view.Tool or "?"), tostring(view and view.Name or "?"), tostring(view and view.Current)), false, false)
		addRow(("Variante equipada (servidor): %s%s"):format(tostring(token or "não detectada"), eqId and (" · id=" .. eqId) or ""), false, false)
		addRow(("Variantes disponíveis: %s"):format(#ids > 0 and table.concat(ids, ", ") or "nenhuma"), false, false)
		addRow("Motivo detalhado no topo da janela e no log (F9).", false, false)
		self:SetRows(rows)
		return
	end

	if focusNode then
		addRow(("Upgrade em foco: %s"):format(tostring(focusNode.Name or focusNode.LevelId)), false, true)
		for _, r in ipairs(focusNode.Requirements or {}) do
			if r.Kind == "Node" then
				if not reqMet(r) then
					addRow(("Requer upgrade anterior: %s"):format(tostring(r.Name or r.Id or "?")), false, false)
				end
			else
				addRow(reqLabel(r), reqMet(r), false)
			end
		end
	elseif doneN >= totalN then
		addRow("Todos os upgrades desta fruta estão ativos!", true, false)
	else
		addRow("Nenhum upgrade liberado agora — motivo no topo da janela.", false, true)
	end
	self:SetRows(rows)
end

local function shortfallText(model)
	local parts = {}
	for _, n in ipairs(model.Nodes) do
		if isLevelNode(n) then
			for _, r in ipairs(n.Requirements or {}) do
				if not reqMet(r) and r.Kind ~= "Node" then
					parts[#parts + 1] = reqLabel(r)
					if #parts >= 3 then
						return table.concat(parts, " · ")
					end
				end
			end
		end
	end
	if #parts == 0 then
		return "upgrade anterior não concluído"
	end
	return table.concat(parts, " · ")
end

----------------------------------------------------------------------
-- resolução de requisitos
----------------------------------------------------------------------
local function classifyQuest(text)
	local t = string.lower(text or "")
	local wantsSkills = string.find(t, "skill", 1, true) ~= nil
	if not wantsSkills and string.find(t, "abilit", 1, true) ~= nil then
		wantsSkills = string.find(t, "tap", 1, true) == nil and string.find(t, "m1", 1, true) == nil
	end
	local targetKind = nil
	if string.find(t, "leviathan", 1, true) then
		targetKind = "leviathan"
	elseif string.find(t, "sea beast", 1, true) or string.find(t, "seabeast", 1, true) then
		targetKind = "seabeast"
	elseif string.find(t, "terror", 1, true) then
		targetKind = "terrshark"
	elseif string.find(t, "piranha", 1, true) then
		targetKind = "piranha"
	elseif string.find(t, "brigade", 1, true) or string.find(t, "ship", 1, true) or string.find(t, "boat", 1, true) then
		targetKind = "ship"
	elseif string.find(t, "crew", 1, true) then
		targetKind = "crew"
	elseif string.find(t, "shark", 1, true) then
		targetKind = "shark"
	end
	local info = {
		skills = wantsSkills,
		fly = string.find(t, "fly", 1, true) ~= nil or string.find(t, "flying", 1, true) ~= nil or string.find(t, "air", 1, true) ~= nil,
		altitude = nil,
		targetKind = targetKind,
		sea = targetKind ~= nil or string.find(t, "sea", 1, true) ~= nil or string.find(t, "ocean", 1, true) ~= nil,
	}
	local alt = string.match(t, "above%s+([%d,]+)%s*studs")
	if not alt then
		alt = string.match(t, "above%s+([%d,]+)")
	end
	if alt then
		info.altitude = tonumber(string.gsub(alt, ",", ""))
	end
	return info
end

local function solveQuest(tool, node, req)
	local info = classifyQuest(req.Name)
	local label = "Quest: " .. tostring(req.Name or "?")
	local function done()
		local _, model = refresh(tool)
		local r = findReqState(model, node.LevelId, "Quest", req.Name)
		if r then
			Panel.action(("%s  (%d/%d)"):format(label, r.Current or 0, r.Needed or 0))
			return reqMet(r)
		end
		return nodeReached(model, node.LevelId)
	end

	if info.altitude and info.altitude > 60 then
		Panel.action(("Quest: subindo %d studs no ar"):format(info.altitude))
		local root = hrp()
		local start = root.Position
		moveTo(Vector3.new(start.X, start.Y + info.altitude + 140, start.Z))
		holdPosition(CFrame.new(start.X, start.Y + info.altitude + 140, start.Z))
		task.wait(rand(1.8, 3.0))
		if info.skills then
			for i = 1, 6 do
				if Run.stop then
					break
				end
				castSkill(SKILL_KEYS[(i % #SKILL_KEYS) + 1])
				task.wait(rand(0.4, 0.65))
			end
		end
		if done() then
			releaseHover()
			return true
		end
		moveTo(start)
		if done() then
			releaseHover()
			return true
		end
	end

	local ok = farmUntil(done, label, {
		castSkills = info.skills == true,
		checkEvery = 4.5,
		burst = (info.skills or info.fly) and 2.2 or 1.5,
		maxTime = info.sea and 600 or 240,
		sea = info.sea,
		targetKind = info.targetKind,
		radius = info.sea and 1800 or CFG.ScanRadius,
		needFruit = info.skills == true,
		useMode = not info.skills,
	})
	return ok
end

local function solveMastery(tool, node, req)
	local target = req.Needed or 0
	local function done()
		local view, model = refresh(tool)
		local cur = view and view.Mastery or 0
		Panel.action(("Farmando maestria da fruta  %d/%d"):format(cur, target))
		return cur >= target or nodeReached(model, node.LevelId)
	end
	return farmUntil(done, "Farm de maestria", {
		checkEvery = 6,
		burst = 1.6,
		maxTime = 900,
		needFruit = true,
	})
end

local MATERIAL_SOURCES = {
	["scrap metal"] = { { "Jungle Pirate", "Forest Pirate" }, Vector3.new(-11976, 332, -10620) },
	["fish tail"] = { { "Fishman Raider", "Fishman Captain" }, Vector3.new(-10993, 332, -8940) },
	["conjured cocoa"] = { { "Chocolate Bar Battler", "Cocoa Warrior" }, Vector3.new(621, 79, -12581) },
	["dragon scale"] = { { "Dragon Crew Archer", "Dragon Crew Warrior" }, Vector3.new(6594, 383, 139) },
	["gunpowder"] = { { "Pistol Billionaire" }, Vector3.new(-85, 86, 6132) },
	["mini tusk"] = { { "Mythological Pirate" }, Vector3.new(-13545, 470, -6917) },
	["demonic wisp"] = { { "Demonic Soul" }, Vector3.new(-9496, 454, 5977) },
	["leather"] = { { "Brute", "Pirate", "Marine Captain" }, nil },
	["vampire fang"] = { { "Vampire" }, nil },
	["magma ore"] = { { "Magma Ninja", "Lava Pirate" }, Vector3.new(-5428, 78, -5959) },
	["ectoplasm"] = { { "Ship Deckhand", "Ship Engineer", "Ship Steward", "Ship Officer" }, Vector3.new(911, 126, 33160) },
	["mystic droplet"] = { { "Water Fighter" }, Vector3.new(-3385, 239, -10542) },
	["radioactive material"] = { { "Factory Staff" }, Vector3.new(295, 73, -56) },
	["angel wings"] = { { "Shanda", "Royal Squad", "Royal Soldier", "Wysper", "Thunder God" }, Vector3.new(-4698, 845, -1912) },
}

local function materialSource(req)
	local t = string.lower(tostring(req.Name or req.Shard or req.Kind or ""))
	for key, src in pairs(MATERIAL_SOURCES) do
		if string.find(t, key, 1, true) then
			return src[1], src[2]
		end
	end
	return nil, nil
end

local function materialTargetKind(req)
	local t = string.lower(tostring(req.Name or req.Shard or req.Kind or ""))
	if string.find(t, "leviathan", 1, true) then
		return "leviathan"
	end
	if string.find(t, "sea beast", 1, true) or string.find(t, "seabeast", 1, true) then
		return "seabeast"
	end
	if string.find(t, "terror", 1, true) then
		return "terrshark"
	end
	if string.find(t, "shark", 1, true) then
		return "shark"
	end
	if string.find(t, "piranha", 1, true) then
		return "piranha"
	end
	if string.find(t, "brigade", 1, true) or string.find(t, "ship", 1, true) or string.find(t, "boat", 1, true) then
		return "ship"
	end
	if string.find(t, "crew", 1, true) then
		return "crew"
	end
	return "seaany"
end

local function findLairEntrance()
	local function matches(m)
		local n = string.lower(m.Name)
		return string.find(n, "dungeon", 1, true) or string.find(n, "lair", 1, true) or string.find(n, "entrance", 1, true) or string.find(n, "burning", 1, true) or string.find(n, "crystal", 1, true) or string.find(n, "demonic", 1, true) or string.find(n, "skyward", 1, true) or string.find(n, "dragonic", 1, true)
	end
	local folder = Workspace:FindFirstChild("SeaEvents")
	if folder then
		for _, m in ipairs(folder:GetChildren()) do
			if matches(m) then
				return m
			end
		end
	end
	for _, m in ipairs(Workspace:GetChildren()) do
		if matches(m) then
			return m
		end
	end
	return nil
end

local function nearestDoorTag(fromPos)
	local best, bestD = nil, nil
	for _, p in ipairs(CollectionService:GetTagged("CaveDungeonDoor")) do
		if p:IsA("BasePart") then
			local d = (p.Position - fromPos).Magnitude
			if not bestD or d < bestD then
				best, bestD = p, d
			end
		end
	end
	return best
end

local function farmLairShards(tool, node, req, done)
	local label = "Shard: " .. tostring(req.Name or req.Shard or "?")
	local deadline = os.clock() + 600
	local zoneIdx = 0
	local entrance = nil
	local boatTried = false
	while not Run.stop and not FarmStop.stop and os.clock() < deadline and not entrance do
		if done() then
			return true
		end
		entrance = findLairEntrance()
		if not entrance then
			if not boatTried then
				boatTried = true
				local seatOk = ensureBoatSeated()
				log("BOAT lair ensure result seat=" .. tostring(seatOk and seatOk.Name) .. " sit=" .. tostring(hum() and hum().Sit))
				if seatOk then
					Panel.action(label .. " · barco pronto — procurando lair embarcado...")
				else
					Panel.action(label .. " · sem barco utilizável — procurando lair voando (fallback)...")
				end
			end
			zoneIdx = zoneIdx % #SEA_ZONES + 1
			Panel.action(label .. (" · procurando entrada de lair no mar (zona %d/%d)..."):format(zoneIdx, #SEA_ZONES))
			local hNow = hum()
			if hNow and hNow.Sit and Boat.seat then
				driveBoatTo(SEA_ZONES[zoneIdx], 90)
			else
				moveTo(SEA_ZONES[zoneIdx] + Vector3.new(0, 90, 0))
				holdPosition(CFrame.new(SEA_ZONES[zoneIdx] + Vector3.new(0, 90, 0)))
			end
			task.wait(4)
		end
	end
	if done() then
		return true
	end
	if not entrance then
		Panel.action(label .. ": nenhuma entrada de lair encontrada no mar (spawn aleatório de Sea Event). Os shards Green/Blue só vêm de Sea Dungeon — tente de novo mais tarde.")
		return false
	end

	Panel.action(label .. " · entrada encontrada — ativando e lutando contra a cópia...")
	leaveBoat()
	moveTo(entrance:GetPivot().Position + Vector3.new(0, 10, 0))
	task.wait(2.5)
	local goneFor = 0
	local function copiesGone()
		if done() then
			return true
		end
		local t = findTarget({ radius = 800, targetKind = "seaany", sea = true })
		if t then
			goneFor = 0
		else
			goneFor = goneFor + 1
		end
		return goneFor >= 2
	end
	farmUntil(copiesGone, label .. " (cópia)", {
		checkEvery = 5,
		burst = 1.6,
		maxTime = 300,
		sea = true,
		targetKind = "seaany",
		radius = 800,
		needFruit = true,
	})
	if done() then
		return true
	end

	local root = hrp()
	local door = root and nearestDoorTag(root.Position)
	if door then
		Panel.action(label .. " · atravessando o portal...")
		moveTo(door.Position + Vector3.new(0, 3, 0))
		task.wait(2)
		pcall(function()
			RF_CaveDungeonAction:InvokeServer({ type = "SkipIntro" })
		end)
	end

	Panel.action(label .. " · farmando dentro do lair...")
	local ok = farmUntil(done, label .. " (lair)", {
		checkEvery = 6,
		burst = 1.6,
		maxTime = 600,
		sea = true,
		targetKind = "seaany",
		radius = 800,
		needFruit = true,
	})
	if ok then
		local r3 = hrp()
		local d3 = r3 and nearestDoorTag(r3.Position)
		if d3 then
			moveTo(d3.Position + Vector3.new(0, 3, 0))
			task.wait(1)
		end
		return true
	end
	Panel.action(label .. ": tempo esgotado no lair (loot parcial fica com você; shards já creditados permanecem).")
	return false
end

local function farmShards(tool, node, req, done)
	local color = string.lower(tostring(req.Name or req.Shard or ""))
	if string.find(color, "yellow", 1, true) then
		Panel.action("Farmando " .. reqLabel(req) .. " · Yellow: afundando navios de Ship Raid...")
		return farmUntil(done, "Yellow Shard (navios)", {
			checkEvery = 6,
			burst = 1.6,
			maxTime = 900,
			sea = true,
			targetKind = "ship",
			radius = 1800,
			needFruit = true,
			castSkills = true,
			allSkills = true,
			boat = true,
		})
	end
	if string.find(color, "orange", 1, true) then
		Panel.action("Farmando " .. reqLabel(req) .. " · Orange: derrotando Sea Beasts...")
		return farmUntil(done, "Orange Shard (Sea Beast)", {
			checkEvery = 6,
			burst = 1.6,
			maxTime = 900,
			sea = true,
			targetKind = "seabeast",
			radius = 1800,
			needFruit = true,
			castSkills = true,
			allSkills = true,
			hoverY = 100,
			boat = true,
		})
	end
	return farmLairShards(tool, node, req, done)
end

local function waitMaterials(tool, node, req)
	local mobs, huntPos = materialSource(req)
	local kind = materialTargetKind(req)
	local isShard = req.Kind == "Shards" or req.Kind == "Shard"
	local label = "Material: " .. tostring(req.Name or req.Shard or req.Kind or "?")
	local function done()
		local _, model = refresh(tool)
		if nodeReached(model, node.LevelId) then
			return true
		end
		local r = findReqState(model, node.LevelId, req.Kind, req.Shard or req.Name or req.Id)
		if r then
			Panel.action("Farmando " .. reqLabel(r))
			if model then
				Panel:UpdateModel(model, nil)
			end
			return reqMet(r)
		end
		return false
	end
	if isShard then
		return farmShards(tool, node, req, done)
	end
	if req.Kind == "Fragments" then
		-- PATCH: 2026-12-30 (revisão puzzle) Fragments NÃO tem fonte dedicada
		-- confirmada no decompile; ramo explícito farma entidades do mar
		-- (seaany) rotulado como genérico, em vez de cair no material padrão
		-- sem explicação. Se o log mostrar que não rende, trocar a fonte aqui.
		Panel.action(("Farmando %s · fonte: mar genérico (entidades do mar; sem solver dedicado de fragments)"):format(reqLabel(req)))
		log("Puzzle: req Fragments via farmUntil sea/seaany (fonte genérica não dedicada): " .. reqLabel(req))
		return farmUntil(done, "Fragments (mar genérico)", {
			checkEvery = 6,
			burst = 1.6,
			maxTime = 900,
			sea = true,
			targetKind = "seaany",
			radius = 1800,
			useMode = true,
		})
	end
	local fonte
	if mobs then
		fonte = table.concat(mobs, "/")
	else
		fonte = tostring(kind)
	end
	Panel.action(("Farmando %s · fonte: %s"):format(reqLabel(req), fonte))
	local matchNames
	if mobs then
		matchNames = {}
		for _, mn in ipairs(mobs) do
			matchNames[#matchNames + 1] = string.lower(mn)
		end
	end
	return farmUntil(done, label, {
		checkEvery = 6,
		burst = 1.6,
		maxTime = 900,
		sea = not isShard and not mobs,
		targetKind = (isShard or mobs) and nil or kind,
		matchNames = matchNames,
		huntPos = huntPos,
		radius = (isShard or mobs) and CFG.ScanRadius or 1800,
		useMode = true,
	})
end

----------------------------------------------------------------------
-- fluxo principal
----------------------------------------------------------------------
local function runAutoPuzzle()
	Run.stop = false
	Panel:Show()
	Panel.action("Analisando fruta equipada e nível do jogador...")

	local t0 = os.clock()
	while not alive() and os.clock() - t0 < 25 and not Run.stop do
		task.wait(0.5)
	end
	if not alive() then
		Panel.action("Personagem não encontrado ou morto.")
		return false
	end

	local tool = ensureFruitEquipped()
	if not tool then
		UI.Fruit.Text = "Nenhuma fruta equipada"
		Panel.action("Nenhuma fruta encontrada. Equipe a fruta que deseja melhorar.")
		return false
	end

	local playerLevel = 0
	pcall(function()
		local data = LocalPlayer:FindFirstChild("Data")
		local dlv = data and data:FindFirstChild("Level")
		if dlv then
			playerLevel = dlv.Value or 0
		end
		if not playerLevel or playerLevel == 0 then
			local ls = LocalPlayer:FindFirstChild("leaderstats")
			local lv = ls and ls:FindFirstChild("Level")
			playerLevel = lv and lv.Value or 0
		end
	end)
	UI.PlayerLevel = playerLevel
	Panel:SetFruit(fruitDisplayName(tool, nil), playerLevel)

	if not openSession() then
		Panel.action("Não foi possível abrir o painel de " .. CFG.NPC .. ". Vá até o Castle, fique perto do NPC e tente novamente. " .. identityDetail(tool, nil))
		return false
	end

	local view, model, refreshErr = refresh(tool)
	-- PATCH: 2026-12-30 (puzzle rework) retry inicial com espera consciente
	-- de cooldown (antes 1 falha transitoria matava a sessao inteira).
	local initTries = 0
	while not view and initTries < 5 and not Run.stop do
		initTries = initTries + 1
		local isCd0 = refreshErr ~= nil and string.find(string.lower(tostring(refreshErr)), "cooldown", 1, true) ~= nil
		Panel.action(("Sincronizando com o servidor... (tentativa inicial %d/5) — %s"):format(initTries, tostring(refreshErr or "sem resposta")))
		sleepRand(isCd0 and 3.0 or 1.2, isCd0 and 5.0 or 2.0)
		view, model, refreshErr = refresh(tool)
	end
	if not view then
		Panel.action("Não consigo ler a Árvore de Habilidades: " .. tostring(refreshErr or "sem detalhes do servidor"))
		log("Diagnóstico: " .. identityDetail(tool, nil))
		Panel:SetRows(diagRows(tostring(refreshErr or "sem detalhes do servidor") .. " | " .. identityDetail(tool, nil)))
		pcall(function()
			ap({ Type = "Close" })
		end)
		return false
	end
	if not model then
		Panel.action("Árvore encontrada, mas sem modelo de upgrades: " .. tostring(refreshErr or "?") .. " | " .. identityDetail(tool, view))
		Panel:SetRows(diagRows(tostring(refreshErr or "?") .. " | " .. identityDetail(tool, view)))
		pcall(function()
			ap({ Type = "Close" })
		end)
		return false
	end
	Panel:UpdateModel(model, view)

	local _, totalInicial = countLevels(model)
	if totalInicial == 0 then
		Panel.action("Sem habilidades para esta variante: " .. modelDiagnostic(model, view, tool))
		pcall(function()
			ap({ Type = "Close" })
		end)
		return false
	end

	local startClock = os.clock()
	local refreshFails = 0
	local unlockFails, unlockFailNode = 0, nil
	local equipFails, equipFailNode = 0, nil
	local allDone = false

	while not Run.stop do
		if os.clock() - startClock > CFG.MaxRuntime then
			Panel.action("Tempo máximo da sessão atingido. Execute novamente para continuar.")
			break
		end
		if not alive() then
			Panel.action("Aguardando renascer...")
			task.wait(1.5)
			continue
		end

		view, model, refreshErr = refresh(tool)
		if not view or not model then
			-- PATCH: 2026-12-30 (puzzle rework) cooldown do servidor nao conta
			-- como falha de sessao: espera maior sem reabrir o painel a toa.
			local isCd = refreshErr ~= nil and string.find(string.lower(tostring(refreshErr)), "cooldown", 1, true) ~= nil
			if isCd then
				Panel.action("Servidor em cooldown (Fruits) — aguardando e tentando de novo...")
				log("Diagnóstico (refresh cooldown): " .. tostring(refreshErr))
				sleepRand(3.0, 5.0)
				continue
			end
			refreshFails = refreshFails + 1
			if refreshFails >= 3 then
				refreshFails = 0
				openSession()
			end
			Panel.action(("Sincronizando com o servidor... (tentativa %d/3) — %s"):format(math.max(refreshFails, 1), tostring(refreshErr or "sem resposta")))
			log("Diagnóstico (refresh): " .. tostring(refreshErr) .. " | " .. identityDetail(tool, view))
			sleepRand(1.1, 2.0)
			continue
		end
		refreshFails = 0
		Panel:UpdateModel(model, view)

		local _, totalLoop = countLevels(model)
		if totalLoop == 0 then
			Panel.action("Sem habilidades retornadas para esta variante: " .. modelDiagnostic(model, view, tool))
			break
		end

		local equipNode = equipCandidate(model)
		if equipNode then
			Panel.action("Equipando upgrade: " .. tostring(equipNode.Name or equipNode.LevelId) .. "...")
			sleepRand(0.35, 0.8)
			local resE = ap({ Type = "EquipLevel", LevelId = equipNode.LevelId, Equipped = true })
			-- PATCH: 2026-12-30 (revisão puzzle) Success sem transição de
			-- Status conta como falha: refresh imediato exigindo Equipped.
			local equipVerified = false
			local whyE = tostring(resE and (resE.Error or resE.Type) or "sem resposta do servidor")
			if resE and resE.Success then
				sleepRand(0.5, 0.9)
				local v2, m2 = refresh(tool)
				if v2 and m2 then
					Panel:UpdateModel(m2, v2)
				end
				if m2 and levelStatus(m2, equipNode.LevelId) == "Equipped" then
					equipVerified = true
				else
					whyE = "Success sem transição p/ Equipped (Status=" .. tostring(m2 and levelStatus(m2, equipNode.LevelId) or "?") .. ")"
				end
			end
			if equipVerified then
				equipFails = 0
				equipFailNode = nil
				log("Upgrade equipado (verificado): " .. tostring(equipNode.LevelId))
			else
				if equipNode.LevelId == equipFailNode then
					equipFails = equipFails + 1
				else
					equipFailNode = equipNode.LevelId
					equipFails = 1
				end
				if equipFails >= 3 then
					Panel.action(("Servidor rejeita equipar %s repetidamente (%s) — diagnóstico: %s"):format(tostring(equipNode.Name or equipNode.LevelId), whyE, modelDiagnostic(model, view, tool)))
					log("EquipLevel streak x3: " .. whyE .. " | " .. identityDetail(tool, view) .. " | " .. modelDiagnostic(model, view, tool))
					equipFails = 0
					sleepRand(8.0, 12.0)
				else
					Panel.action(("Não equipou %s (%s): %s"):format(tostring(equipNode.Name or equipNode.LevelId), tostring(equipNode.LevelId), whyE))
					log("Falha ao equipar: " .. whyE .. " | " .. identityDetail(tool, view))
					sleepRand(1.4, 2.6)
				end
			end
			continue
		end

		local node = availableNode(model)
		if node then
			Panel.action("Desbloqueando upgrade: " .. tostring(node.Name or node.LevelId) .. "...")
			sleepRand(0.35, 0.85)
			local res = ap({ Type = "UnlockLevel", LevelId = node.LevelId })
			-- PATCH: 2026-12-30 (revisão puzzle) Success sem transição de
			-- Status conta como falha: refresh imediato exigindo
			-- Owned/Equipped/Unlocked. Equip continua no próximo ciclo via
			-- equipCandidate (verificado lá também), sem EquipLevel cego aqui.
			local unlockVerified = false
			local why = tostring(res and (res.Error or res.Type) or "sem resposta do servidor")
			if res and res.Success then
				sleepRand(0.5, 0.9)
				local v2, m2 = refresh(tool)
				if v2 and m2 then
					Panel:UpdateModel(m2, v2)
				end
				if m2 and nodeReached(m2, node.LevelId) then
					unlockVerified = true
				else
					why = "Success sem transição p/ Owned (Status=" .. tostring(m2 and levelStatus(m2, node.LevelId) or "?") .. ")"
				end
			end
			if unlockVerified then
				unlockFails = 0
				unlockFailNode = nil
				log("Upgrade desbloqueado (verificado): " .. tostring(node.LevelId))
				sleepRand(0.4, 0.8)
			else
				-- PATCH: 2026-12-30 (puzzle rework) streak no mesmo no: 3a
				-- rejeicao seguida => diagnostico completo + espera longa
				-- (antes: loop 1,4-2,6s martelando o mesmo UnlockLevel).
				if node.LevelId == unlockFailNode then
					unlockFails = unlockFails + 1
				else
					unlockFailNode = node.LevelId
					unlockFails = 1
				end
				if unlockFails >= 3 then
					Panel.action(("Servidor rejeita %s repetidamente (%s) — diagnóstico: %s"):format(tostring(node.Name or node.LevelId), why, modelDiagnostic(model, view, tool)))
					log("UnlockLevel streak x3: " .. why .. " | " .. identityDetail(tool, view) .. " | " .. modelDiagnostic(model, view, tool))
					unlockFails = 0
					sleepRand(8.0, 12.0)
				else
					Panel.action(("Não desbloqueou %s (%s): %s. O servidor rejeitou — confira os itens faltantes na lista."):format(tostring(node.Name or node.LevelId), tostring(node.LevelId), why))
					log("Falha ao desbloquear: " .. why .. " | " .. identityDetail(tool, view))
					sleepRand(1.4, 2.6)
				end
			end
			continue
		end

		local cand, req, kind = firstCandidate(model)
		if cand and kind == "farm" then
			if req.Kind == "Quest" then
				if solveQuest(tool, cand, req) == false then
					Panel.action(("Quest não concluída a tempo: %s (%s/%s). Reavaliando requisitos..."):format(tostring(req.Name or "?"), tostring(req.Current or 0), tostring(req.Needed or 0)))
				end
			elseif req.Kind == "Mastery" then
				if solveMastery(tool, cand, req) == false then
					Panel.action(("Maestria não atingida a tempo: %s/%s (faltam %s). Reavaliando requisitos..."):format(tostring(req.Current or 0), tostring(req.Needed or 0), tostring(math.max(0, (req.Needed or 0) - (req.Current or 0)))))
				end
			end
			continue
		elseif cand and kind == "material" then
			if waitMaterials(tool, cand, req) == false then
				Panel.action(("Não consegui farmar a tempo: %s (%s/%s). Vou reavaliar os requisitos e tentar outra fonte."):format(tostring(req.Name or req.Shard or req.Kind or "?"), tostring(req.Current or 0), tostring(req.Needed or 0)))
			end
			continue
		end

		local doneN, totalN = countLevels(model)
		-- PATCH: 2026-12-30 (revisão puzzle) 100% exige zero Level Owned
		-- pendente de equip (countLevels conta Owned como done p/ progresso).
		if totalN > 0 and doneN >= totalN and not equipCandidate(model) then
			allDone = true
			break
		end
		Panel.action("Não avançou: " .. modelDiagnostic(model, view, tool))
		sleepRand(CFG.MaterialsWait - 0.6, CFG.MaterialsWait + 0.8)
	end

	if not allDone and not Run.stop then
		view, model = refresh(tool)
		if view and model then
			Panel:UpdateModel(model, view)
			local doneN, totalN = countLevels(model)
			allDone = totalN > 0 and doneN >= totalN and not equipCandidate(model)
		end
	end

	if allDone then
		pcall(function()
			ap({ Type = "Close" })
		end)
		Panel:Hide()
		local fruitName = fruitDisplayName(tool, view)
		Library:Notify({
			Title = "Auto Fruit Puzzle",
			Description = ("<b>%s</b> está <font color=\"rgb(255,43,43)\">100%% upgradada</font>! Todas as quests e maestrias concluídas."):format(fruitName),
			Duration = 15,
		})
		log("Fruta 100% upgradada: " .. fruitName)
		return true
	end
	return false
end

----------------------------------------------------------------------
-- Auto Farm (quests por nível) + Auto Mastery
----------------------------------------------------------------------
local QuestsData = nil
do
	local ok, q = pcall(function()
		return require(ReplicatedStorage:WaitForChild("Quests"))
	end)
	if ok and type(q) == "table" then
		QuestsData = q
	end
end

local AF = { active = false, stop = false }

local function playerLevelNow()
	local lv = 0
	pcall(function()
		local data = LocalPlayer:FindFirstChild("Data")
		local l = data and data:FindFirstChild("Level")
		if l then
			lv = l.Value or 0
		end
		if not lv or lv == 0 then
			local ls = LocalPlayer:FindFirstChild("leaderstats")
			local l2 = ls and ls:FindFirstChild("Level")
			lv = l2 and l2.Value or 0
		end
	end)
	return lv or 0
end

local function parseSpawnLevel(name)
	local n = string.match(name or "", "%[Lv%.%s*(%d+)%]")
	return n and tonumber(n) or nil
end

local function spawnMobName(name)
	return string.gsub(name or "", "%s*%[Lv%.%s*%d+%]", "")
end

local function pickMobByLevel(level, allowUnderwater)
	local world = Workspace:FindFirstChild("_WorldOrigin")
	local spawns = world and world:FindFirstChild("EnemySpawns")
	local root = hrp()
	if not spawns or not root then
		return nil
	end
	local cands = {}
	for _, c in ipairs(spawns:GetChildren()) do
		local sl = parseSpawnLevel(c.Name)
		if sl and sl <= level then
			local ok, cf = pcall(function()
				return c.CFrame
			end)
			if ok and typeof(cf) == "CFrame" then
				cands[#cands + 1] = { Mob = spawnMobName(c.Name), SpawnLevel = sl, Pos = cf.Position, Dist = (cf.Position - root.Position).Magnitude, Underwater = cf.Position.Y < -100 }
			end
		end
	end
	if #cands == 0 then
		return nil
	end
	table.sort(cands, function(a, b)
		if a.SpawnLevel ~= b.SpawnLevel then
			return a.SpawnLevel > b.SpawnLevel
		end
		return a.Dist < b.Dist
	end)
	if allowUnderwater == false then
		for _, cand in ipairs(cands) do
			if not cand.Underwater then
				return cand
			end
		end
		return nil
	end
	return cands[1]
end

local function findQuestForMob(mob, level)
	if not QuestsData or not mob then
		return nil
	end
	local ml = string.lower(mob)
	local best = nil
	for qname, tasks in pairs(QuestsData) do
		if type(tasks) == "table" then
			for idx, entry in ipairs(tasks) do
				if type(entry) == "table" and type(entry.Task) == "table" and (entry.LevelReq or 0) <= level then
					for m, count in pairs(entry.Task) do
						if string.lower(tostring(m)) == ml and type(count) == "number" and count > 1 then
							if not best or (entry.LevelReq or 0) > best.LevelReq then
								best = { Name = qname, Idx = idx, Mob = m, Count = count, LevelReq = entry.LevelReq or 0 }
							end
						end
					end
				end
			end
		end
	end
	return best
end

local function findQuestGiverNear(pos)
	if not pos then
		return nil, nil
	end
	local best, bestD, bestName, bestModel = nil, nil, nil, nil
	for _, entry in ipairs({ { Workspace:FindFirstChild("NPCs"), "WS" }, { ReplicatedStorage:FindFirstChild("NPCs"), "RS" } }) do
		local folder = entry[1]
		if folder then
			for _, m in ipairs(folder:GetChildren()) do
				if string.find(string.lower(m.Name), "quest giver", 1, true) then
					local ok, cf = pcall(function()
						return m:GetPivot()
					end)
					if ok then
						local d = (cf.Position - pos).Magnitude
						if not bestD or d < bestD then
							best, bestD, bestName, bestModel = cf.Position, d, m.Name, m
						end
					end
				end
			end
		end
	end
	return best, bestName, bestModel
end

local function pickQuest(level)
	if not QuestsData then
		return nil
	end
	local best
	for qname, tasks in pairs(QuestsData) do
		if type(tasks) == "table" then
			for idx, entry in ipairs(tasks) do
				if type(entry) == "table" and type(entry.Task) == "table" and (entry.LevelReq or 0) <= level then
					for mob, count in pairs(entry.Task) do
						if type(count) == "number" and count > 1 then
							if not best or (entry.LevelReq or 0) > best.LevelReq then
								best = { Name = qname, Idx = idx, Mob = mob, Count = count, LevelReq = entry.LevelReq or 0 }
							end
						end
					end
				end
			end
		end
	end
	return best
end

local function travelSubmerged()
	local root0 = hrp()
	-- PATCH: 2026-12-30 (revisao4) so conta como "chegou" em Y<-1000 (interior
	-- da ilha): Y<-200 sozinho casava no meio do transito do teleporte e o
	-- farmUntil disparava needSubmerged falso no mesmo segundo (09:44:26).
	-- (revisao4b) alternativa p/ spawn raso: Y<-200 com XZ perto da ilha.
	local function arrivedDeep(r)
		if not r then
			return false
		end
		if r.Position.Y < -1000 then
			return true
		end
		if r.Position.Y < -200 and (Vector3.new(r.Position.X, 0, r.Position.Z) - Vector3.new(11427.92, 0, 9726.24)).Magnitude < 6000 then
			return true
		end
		return false
	end
	if arrivedDeep(root0) then
		log("SUBMARINE already submerged (Y<-1000) — skipping portal")
		return true
	end
	local function findWorker()
		local root = hrp()
		local best, bestD, bestSrc = nil, nil, nil
		for _, entry in ipairs({ { Workspace:FindFirstChild("NPCs"), "WS" }, { ReplicatedStorage:FindFirstChild("NPCs"), "RS" } }) do
			local folder, label = entry[1], entry[2]
			if folder and root then
				for _, m in ipairs(folder:GetChildren()) do
					if string.find(string.lower(m.Name), "submarine worker") then
						local ok, cf = pcall(function()
							return m:GetPivot()
						end)
						if ok and cf.Position.Y > -100 then
							local d = (cf.Position - root.Position).Magnitude
							if not bestD or d < bestD then
								best, bestD, bestSrc = m, d, label
							end
						end
					end
				end
			end
		end
		return best, bestSrc
	end
	local worker, src = findWorker()
	if worker then
		local ok, cf = pcall(function()
			return worker:GetPivot()
		end)
		if ok then
			log(("SUBMARINE worker found source=%s pos=%s"):format(tostring(src), tostring(cf.Position)))
			moveTo(cf.Position + Vector3.new(0, 6, 0))
			task.wait(0.5)
		end
	else
		log("SUBMARINE worker (above water) not found in WS/RS NPCs — fallback coord -16417.6, 74.26, 1811.3")
		moveTo(Vector3.new(-16417.6, 74.26, 1811.3))
		task.wait(0.5)
	end
	-- PATCH: 2026-12-30 (farm rework) o pre-passo CommF "NPC" NAO e
	-- sustentado pelo texto oficial: a entrada legitima e dialogo local
	-- (registro NPCManager "Submarine Worker" em
	-- TikiSubmarineController:271) -> AskKilledTikiBoss no RF
	-- SubmarineWorkerSpeak (:193; o dialogo so oferece a viagem se o
	-- retorno for true, :251) -> TravelToSubmergedIsland no mesmo RF
	-- (:212). O loop de nivel do Banana tambem viaja sem CommF
	-- (banana_hub.txt:2812). Substituido pelo gate oficial logado, SEM
	-- abortar quando ask~=true: se o servidor nao o exige no handler do
	-- Travel (SSS invisivel = ponto cego), abortar aqui quebraria a
	-- entrada que os logs antigos provavam; a chegada continua decidida
	-- pela geometria (arrivedDeep abaixo).
	-- PATCH: 2026-12-30 (revisão) dialogo aberto antes do Ask (mesmo
	-- OnTalkToNPC do retorno :3204-3210): sem sessao, ask=false era o
	-- resultado esperado mesmo com gate exigido — nao discriminava nada.
	-- Probe UNIDIRECIONAL: ask~=true + arrivedDeep => Travel aceito sem
	-- Ask=true NESTA sessao. O inverso NAO conclui (CommF removido, sessao
	-- e Lock/Load do JumpTo :207-212 variam juntas; isolar antes de afirmar).
	if worker then
		local okTalkE, errTalkE = pcall(function()
			OnTalkToNPC:FireServer(worker)
		end)
		log(("SUBMARINE entry OnTalkToNPC ok=%s err=%s"):format(tostring(okTalkE), tostring(errTalkE)))
		task.wait(1.0)
	end
	local askOk, askRes = pcall(function()
		return RF_SubmarineWorkerSpeak:InvokeServer("AskKilledTikiBoss")
	end)
	log(("SUBMARINE askTiki ok=%s res=%s"):format(tostring(askOk), tostring(askRes)))
	task.wait(0.5)
	-- PATCH: 2026-12-30 (revisão) recheck de parada apos os yields de
	-- dialogo/Ask: stop durante o invoke nao pode disparar o Travel.
	if Run.stop or FarmStop.stop then
		log("SUBMARINE entry abortada por stop apos Ask (antes do Travel)")
		return false
	end
	local ok, res = pcall(function()
		return RF_SubmarineWorkerSpeak:InvokeServer("TravelToSubmergedIsland")
	end)
	log(("SUBMARINE travel ok=%s res=%s"):format(tostring(ok), tostring(res)))
	local t = 0
	repeat
		task.wait(0.3)
		t = t + 0.3
		local rN = hrp()
		if arrivedDeep(rN) then
			break
		end
	until t > 30 or Run.stop or FarmStop.stop
	local rEnd = hrp()
	if arrivedDeep(rEnd) then
		task.wait(1)
		log("SUBMARINE arrived (Y<-1000)")
		return true
	end
	log(("SUBMARINE travel nao chegou (Y=%s)"):format(tostring(rEnd and math.floor(rEnd.Position.Y) or -9999)))
	return false
end

local function questFrame()
	local pg = LocalPlayer:FindFirstChild("PlayerGui")
	local main = pg and pg:FindFirstChild("Main")
	return main and main:FindFirstChild("Quest")
end

local function questTitleText()
	local qf = questFrame()
	local container = qf and qf:FindFirstChild("Container")
	local title = container and container:FindFirstChild("QuestTitle")
	local lbl = title and title:FindFirstChild("Title")
	return lbl and tostring(lbl.Text) or ""
end

-- PATCH: 2026-12-30 (revisao2) ignora CrewName ("1/25" da tripulacao casava
-- primeiro e poluía poll/qdone — log 09:32:08) e, com expectNeed, so aceita
-- label cujo denominador e o da quest esperada.
local qpWide = { at = -10 }

-- PATCH: 2026-12-30 (rework) espelho QuestUpdate (server->client; o
-- QuestController do jogo escuta o mesmo remote): guarda o ultimo payload e
-- extrai (cur,need) por expectNeed. Shape do payload = DESCONHECIDO ate o
-- log provar — as 3 primeiras chegadas sao logadas com keys/tipos.
local questMirror = { raw = nil, at = 0, seen = 0 }

questMirror.extract = function(expectNeed)
	local raw = questMirror.raw
	if type(raw) ~= "table" or os.clock() - questMirror.at > 15 then
		return nil, nil
	end
	-- PATCH: 2026-12-30 (rework2) extracao por CHAVE do QuestData (shape
	-- provado: QuestController repassa arg1; usoQuestWindow soma
	-- Progress[task] sobre Info.Task[task].Amount): total so vale se o
	-- denominador somado == expectNeed.
	do
		local data = raw
		if data.Info == nil and type(data[1]) == "table" then
			data = data[1]
		end
		if type(data) == "table" and type(data.Info) == "table" and type(data.Info.Task) == "table" then
			local prog = type(data.Progress) == "table" and data.Progress or {}
			local sumCur, sumAmt = 0, 0
			for taskKey, amtRaw in pairs(data.Info.Task) do
				local amt = type(amtRaw) == "number" and amtRaw or (type(amtRaw) == "table" and type(amtRaw.Amount) == "number" and amtRaw.Amount or nil)
				if amt then
					sumAmt = sumAmt + amt
					local cv = prog[taskKey]
					if cv == true then
						sumCur = sumCur + amt
					elseif type(cv) == "number" then
						sumCur = sumCur + math.clamp(cv, 0, amt)
					end
				end
			end
			if sumAmt == expectNeed and sumAmt > 0 then
				return sumCur, sumAmt
			end
		end
		-- forma reconhecida mas soma nao fechou (quest multi-task?): nao
		-- cai no par generico — label segue como fonte, espelho fica nil.
		if type(data) == "table" and type(data.Info) == "table" and type(data.Info.Task) == "table" then
			return nil, nil
		end
	end
	local found = nil
	local function walk(t, depth)
		if depth > 4 or found then
			return
		end
		local vals = {}
		for _, v in pairs(t) do
			if type(v) == "number" then
				vals[#vals + 1] = v
			elseif type(v) == "table" then
				walk(v, depth + 1)
				if found then
					return
				end
			end
		end
		for i = 1, #vals do
			for j = 1, #vals do
				if i ~= j and vals[j] == expectNeed and vals[i] >= 0 and vals[i] <= expectNeed then
					found = { vals[i], vals[j] }
					return
				end
			end
		end
	end
	walk(raw, 0)
	if found then
		return found[1], found[2]
	end
	return nil, nil
end

do
	local qu = Remotes:WaitForChild("QuestUpdate", 10)
	if qu then
		qu.OnClientEvent:Connect(function(...)
			local args = { ... }
			questMirror.raw = (#args == 1 and args[1]) or args
			questMirror.at = os.clock()
			questMirror.seen = questMirror.seen + 1
			if questMirror.seen <= 3 then
				local parts = {}
				for i = 1, math.min(#args, 4) do
					local v = args[i]
					if type(v) == "table" then
						local keys = {}
						for k2 in pairs(v) do
							table.insert(keys, tostring(k2))
							if #keys >= 10 then
								break
							end
						end
						table.insert(parts, "table{" .. table.concat(keys, ",") .. "}")
						local pv = v.Progress
						if type(pv) == "table" then
							local sk = {}
							for k2, v2 in pairs(pv) do
								table.insert(sk, tostring(k2) .. "=" .. type(v2) .. "(" .. string.sub(tostring(v2), 1, 16) .. ")")
								if #sk >= 6 then
									break
								end
							end
							table.insert(parts, "Progress{" .. table.concat(sk, ",") .. "}")
						elseif pv ~= nil then
							table.insert(parts, "Progress=" .. tostring(pv))
						end
					else
						table.insert(parts, type(v) .. "=" .. string.sub(tostring(v), 1, 40))
					end
				end
				log("AutoFarm QuestUpdate payload #" .. questMirror.seen .. ": " .. table.concat(parts, " | "))
			end
		end)
	end
end

local function questProgress(expectNeed)
	local function scan(container)
		for _, d in ipairs(container:GetDescendants()) do
			if d:IsA("TextLabel") and d.Visible and d.Name ~= "CrewName" then
				local cur, need = string.match(d.Text or "", "(%d+)%s*/%s*(%d+)")
				if cur and need then
					local c, n = tonumber(cur), tonumber(need)
					if expectNeed == nil or n == expectNeed then
						-- PATCH: 2026-12-30 (revisao3) ancestral visivel: label
						-- com frame pai oculto nao conta como progresso atual.
						local o, vis = d, true
						while o do
							if o:IsA("GuiObject") and not o.Visible then
								vis = false
								break
							end
							if o:IsA("ScreenGui") and not o.Enabled then
								vis = false
								break
							end
							o = o.Parent
						end
						if vis then
							return c, n, d.Name
						end
					end
				end
			end
		end
		return nil, nil, nil
	end
	-- PATCH: 2026-12-30 (revisao3) sem depender de QuestFrame.Visible (poll
	-- voltava nil/nil — log 09:37:57): labels individuais ja sao checados por
	-- Visible no scan; ultimo recurso varre o PlayerGui inteiro (so com
	-- expectNeed, p/ nao casar label estranho de outra GUI).
	local qf = questFrame()
	if qf then
		local c, n, lbl = scan(qf)
		if c ~= nil then
			return c, n, lbl
		end
	end
	local pg = LocalPlayer:FindFirstChild("PlayerGui")
	if not pg then
		return nil, nil
	end
	local main = pg:FindFirstChild("Main")
	if main then
		local c, n, lbl = scan(main)
		if c ~= nil then
			return c, n, lbl
		end
	end
	-- PATCH: 2026-12-30 (rework review) espelho so como FALLBACK apos os
	-- scans de label: extracao heuristica por par numerico nao tem precedencia
	-- sobre o label visivel (podia autorizar abandono com campo alheio).
	if expectNeed ~= nil then
		local mc, mn = questMirror.extract(expectNeed)
		if mc ~= nil then
			return mc, mn, "QuestUpdate"
		end
	end
	if expectNeed ~= nil then
		-- PATCH: 2026-12-30 (revisao3) scan largo do PlayerGui throttled (2s,
		-- cache por expectNeed): poll de 0,4s nao revarre a GUI inteira.
		if qpWide.need == expectNeed and os.clock() - qpWide.at < 2 then
			if qpWide.cur ~= nil then
				return qpWide.cur, expectNeed, qpWide.lbl
			end
		else
			local c, n, lbl = scan(pg)
			qpWide.at, qpWide.need, qpWide.cur, qpWide.lbl = os.clock(), expectNeed, c, lbl
			if c ~= nil then
				return c, n, lbl
			end
		end
	end
	return nil, nil
end

local function autoFarmLoop()
	-- PATCH: 2026-12-30 (revisao2) quest errada de mesmo Count (titulo vazio
	-- nao identifica o mob): ciclo inteiro sem o cur andar => forceReaccept.
	local forceReaccept = false
	while AF.active and not AF.stop do
		if not alive() then
			Panel.action("Auto Farm: aguardando renascer...")
			task.wait(1.5)
			continue
		end
		local level = playerLevelNow()
		local pick = pickMobByLevel(level)
		local q = pick and findQuestForMob(pick.Mob, level) or nil
		if not pick then
			q = pickQuest(level)
			if not q then
				Panel.action(("Auto Farm: nenhum spawn <= nível %d — farmando mobs no spawn."):format(level))
				farmUntil(function()
					return AF.stop
				end, "Auto Farm (mobs)", {
					checkEvery = 8,
					burst = 1.6,
					maxTime = 120,
					useMode = true,
				})
				continue
			end
			pick = { Mob = q.Mob, SpawnLevel = q.LevelReq, Pos = nil, Dist = -1 }
		end
		local mobLower = string.lower(pick.Mob)
		local submergedOk = not pick.Underwater
		if pick.Underwater then
			Panel.action("Auto Farm: alvo submerso — indo ao portal do Submarine Worker...")
			submergedOk = travelSubmerged()
			if not submergedOk then
				local alt = pickMobByLevel(level, false)
				if alt then
					pick = alt
					mobLower = string.lower(pick.Mob)
					q = findQuestForMob(pick.Mob, level)
					submergedOk = true
					Panel.action(("Auto Farm: portal submerso falhou — alvo acima da água: %s [Lv %d]"):format(pick.Mob, pick.SpawnLevel))
					log(("AutoFarm submerged travel failed, fallback mob=%s spawnLv=%d"):format(pick.Mob, pick.SpawnLevel))
				else
					Panel.action("Auto Farm: portal submerso falhou e sem alvo acima da água — tentando de novo...")
					log("AutoFarm submerged travel failed, no above-water fallback")
					task.wait(3)
					continue
				end
			end
		end
		-- PATCH: 2026-12-30 alvo acima da agua mas jogador submerso (quest
		-- submersa anterior): sair pelo Worker2 antes de viajar ao spawn —
		-- antes o tween cruzava o teto da ilha e o farm ficava preso embaixo.
		if not pick.Underwater then
			local rS = hrp()
			if rS and rS.Position.Y < -200 then
				Panel.action("Auto Farm: alvo acima da água — saindo da ilha submersa pelo Submarine Worker2...")
				log("AutoFarm submerged player + target above water — returnFromSubmerged")
				if not returnFromSubmerged(pick.Pos) then
					-- PATCH: 2026-12-30 (revisao) stop nao mata o personagem;
					-- apos o reset o ciclo reavalia do topo (continue).
					if Run.stop or FarmStop.stop or AF.stop then
						log("AutoFarm returnFromSubmerged falhou mas stop ativo — sem reset")
					else
						log("AutoFarm returnFromSubmerged falhou — reset como ultimo recurso")
						local hhS = hum()
						if hhS then
							pcall(function()
								hhS.Health = 0
							end)
						end
						task.wait(3)
						continue
					end
				end
			end
		end
		if q and q.Name == "FishmanQuest" and pick.Pos then
			local r0 = hrp()
			if r0 and (pick.Pos - r0.Position).Magnitude > 10000 then
				local resE = nil
				pcall(function()
					resE = CommF:InvokeServer("requestEntrance", Vector3.new(61163.85, 11.67, 1819.78))
				end)
				log(("AutoFarm Fishman portal requestEntrance res=%s"):format(tostring(resE)))
				task.wait(2)
			end
		end
		local titleNow = string.lower(questTitleText())
		-- PATCH: 2026-12-30 (revisao2) titulo volta vazio na GUI atual (log
		-- 09:32:08: title="") — quest ativa = label de progresso validado
		-- presente (need==q.Count); titulo fica so como evidencia no log.
		-- Antes: title="" => questActive sempre falso => Abandon+Start a cada
		-- ciclo resetando o progresso da quest.
		local preActiveCur = q and questProgress(q.Count) or nil
		local questActive = q ~= nil and preActiveCur ~= nil and not forceReaccept
		local giverModel = nil
		if pick.Pos and submergedOk and not questActive then
			local giverPos, giverName = nil, nil
			if q then
				giverPos, giverName, giverModel = findQuestGiverNear(pick.Pos)
			end
			-- PATCH: 2026-12-30 (revisao) chegada ao giver vira gate pela
			-- distancia MEDIDA apos o hold (distHFinal>6 => retry sem remote).
			-- (revisao2) moveOk fora do gate: holdPosition ja snapou o HRP p/
			-- giver+8 com distH=0 mesmo com moveTo falso — log 09:31:18
			-- retryava sem StartQuest estando no NPC.
			local giverFailed = false
			if giverPos and (giverPos - pick.Pos).Magnitude < 2500 then
				local moveOk = false
				if pick.Underwater then
					moveOk = moveToStepped(giverPos + Vector3.new(0, 8, 0))
				else
					moveOk = moveTo(giverPos + Vector3.new(0, 8, 0))
				end
				-- PATCH: 2026-12-30 chegada verificada no giver (hold + espera
				-- ate distH<=6, padrao Nousigi) antes do remote de quest;
				-- antes o jogador caia do +8 durante o invoke.
				holdPosition(CFrame.new(giverPos + Vector3.new(0, 8, 0)))
				log(("AutoFarm quest giver %s near spawn %s dist=%d"):format(tostring(giverName), pick.Mob, math.floor((giverPos - pick.Pos).Magnitude)))
				local tG = os.clock()
				while os.clock() - tG < 4 and not Run.stop and not FarmStop.stop do
					local rG = hrp()
					if not rG then
						break
					end
					local hd = (Vector3.new(rG.Position.X, 0, rG.Position.Z) - Vector3.new(giverPos.X, 0, giverPos.Z)).Magnitude
					if hd <= 6 then
						break
					end
					holdPosition(CFrame.new(giverPos + Vector3.new(0, 8, 0)))
					task.wait(0.3)
				end
				local distHFinal = 9999
				local rG2 = hrp()
				if rG2 then
					distHFinal = (Vector3.new(rG2.Position.X, 0, rG2.Position.Z) - Vector3.new(giverPos.X, 0, giverPos.Z)).Magnitude
					log(("AutoFarm giver chegada moveOk=%s distH=%d distV=%d"):format(tostring(moveOk), math.floor(distHFinal), math.floor(math.abs(rG2.Position.Y - giverPos.Y))))
				end
				if distHFinal > 6 then
					giverFailed = true
				end
			else
				moveTo(pick.Pos + Vector3.new(0, 15, 0))
			end
			if giverFailed then
				Panel.action("Auto Farm: nao consegui chegar ao NPC da quest — tentando de novo...")
				log("AutoFarm giver nao alcancado — retry sem StartQuest")
				task.wait(0.5)
				continue
			end
		end
		-- PATCH: 2026-12-30 aceite revalidado: loga ok/err dos dois pcall,
		-- trata erro como recusa (antes res=nil de erro caia como sucesso) e
		-- faz poll ate a GUI mostrar progresso nao-cheio apos o StartQuest.
		-- Progresso cheio na entrada (quest antiga completa) forca re-aceite.
		local seenNotFull = false
		-- PATCH: 2026-12-30 (revisao) snapshot pre-StartQuest: mudanca de
		-- tupla (cur/need) apos o aceite tambem prova reset, sem exigir
		-- amostra cur<need (lag da GUI pode esconder o 0/8).
		local seenChanged = false
		local preCur, preNeed = nil, nil
		if q then
			preCur, preNeed = questProgress(q.Count)
		end
		local function abandonAndStart(withAbandon)
			-- PATCH: 2026-12-30 (rework) nunca abandonar sem prova: abandona so
			-- com quest provadamente cheia/errada (caller decide); sem prova,
			-- StartQuest direto (recusa vira log, nao reset de progresso).
			local okAb, errAb = true, withAbandon == false and "skipped(no-proof)" or nil
			if withAbandon ~= false then
			okAb, errAb = pcall(function()
				CommF:InvokeServer("AbandonQuest")
			end)
			if not okAb then
				-- PATCH: 2026-12-30 (revisao) abandon falhou: retry 1x explicito
				-- (antes seguia p/ StartQuest e o poll podia ler a quest antiga).
				log("AutoFarm AbandonQuest falhou (" .. tostring(errAb) .. ") — retry 1x")
				task.wait(0.5)
				okAb, errAb = pcall(function()
					CommF:InvokeServer("AbandonQuest")
				end)
				if not okAb then
					Panel.action("Auto Farm: AbandonQuest falhou 2x — aceite incerto, logando p/ conferencia.")
				end
			end
			end -- fim withAbandon
			task.wait(0.15)
			local okSq, res = pcall(function()
				return CommF:InvokeServer("StartQuest", q.Name, q.Idx)
			end)
			log(("AutoFarm AbandonQuest ok=%s err=%s | StartQuest ok=%s res=%s"):format(tostring(okAb), tostring(errAb), tostring(okSq), tostring(res)))
			if not okSq or (type(res) == "string" and res ~= "") then
				Panel.action(("Auto Farm: StartQuest %s recusou (%s) — farmando %s mesmo assim."):format(q.Name, tostring(res), pick.Mob))
				log("Auto Farm StartQuest " .. q.Name .. ": " .. tostring(res))
			else
				Panel.action(("Auto Farm: quest %s [%d] — derrotar %s x%d"):format(q.Name, q.Idx, pick.Mob, q.Count))
			end
		end
		local function pollQuestReset(tag)
			local t0 = os.clock()
			while os.clock() - t0 < 6 and not Run.stop and not FarmStop.stop do
				local cur, need, lbl = questProgress(q.Count)
				-- PATCH: 2026-12-30 (revisao) poll valida need==q.Count e titulo
				-- (mesma guarda do qdone) + aceita mudanca de tupla vs snapshot.
				local titleP = string.lower(questTitleText())
				local labelOk = cur ~= nil and need ~= nil and need == q.Count and (titleP == "" or string.find(titleP, mobLower, 1, true) ~= nil)
				if labelOk and cur < need then
					seenNotFull = true
					log(("AutoFarm pollQuestReset ok tag=%s progress=%d/%d label=%s title=%q"):format(tag, cur, need, tostring(lbl), questTitleText()))
					return true
				end
				if labelOk and preCur ~= nil and (cur ~= preCur or need ~= preNeed) then
					seenChanged = true
					log(("AutoFarm pollQuestReset mudou tag=%s pre=%s/%s agora=%d/%d label=%s title=%q"):format(tag, tostring(preCur), tostring(preNeed), cur, need, tostring(lbl), questTitleText()))
					return true
				end
				task.wait(0.4)
			end
			local cur, need, lbl = questProgress(q.Count)
			log(("AutoFarm pollQuestReset timeout tag=%s title=%q progress=%s/%s label=%s"):format(tag, questTitleText(), tostring(cur), tostring(need), tostring(lbl)))
			-- PATCH: 2026-12-30 (revisao3) dump dos labels visiveis da quest
			-- p/ localizar onde o progresso mora na GUI atual (nil/nil em 09:37:57).
			local shown = 0
			local pgDbg = LocalPlayer:FindFirstChild("PlayerGui")
			for _, container in ipairs({ questFrame(), pgDbg and pgDbg:FindFirstChild("Main") }) do
				if container and shown < 14 then
					for _, d in ipairs(container:GetDescendants()) do
						if shown >= 14 then
							break
						end
						if d:IsA("TextLabel") and d.Visible and (d.Text or "") ~= "" then
							shown = shown + 1
							log(("AutoFarm pollQuestReset guiLabel %s text=%q"):format(d.Name, string.sub(d.Text, 1, 60)))
						end
					end
				end
			end
			return false
		end
		-- PATCH: 2026-12-30 (revisao) sem remote de quest apos stop; entrada so
		-- forca re-aceite/se-marca com label validado (need==q.Count).
		if q and not questActive and not AF.stop and not FarmStop.stop and not Run.stop then
			-- PATCH: 2026-12-30 (rework) sessao oficial antes do direto:
			-- OnTalkToNPC(modelo) abre o dialogo como o jogo faz; StartQuest
			-- direto segue como caminho provado em runtime (fallback).
			if giverModel then
				local okTalk, errTalk = pcall(function()
					OnTalkToNPC:FireServer(giverModel)
				end)
				log(("AutoFarm OnTalkToNPC giver ok=%s err=%s"):format(tostring(okTalk), tostring(errTalk)))
				task.wait(0.8)
			end
			local provenFull = preCur ~= nil and preCur >= q.Count
			local shouldAbandon = forceReaccept or provenFull
			abandonAndStart(shouldAbandon)
			pollQuestReset("startquest")
			forceReaccept = false
		elseif q and not AF.stop then
			local cur0, need0, lbl0 = questProgress(q.Count)
			log(("Auto Farm: quest %s ja ativa (%s) — nao reiniciando progress=%s/%s label=%s"):format(q.Name, tostring(questTitleText()), tostring(cur0), tostring(need0), tostring(lbl0)))
			if cur0 and need0 and need0 == q.Count and cur0 >= need0 then
				log("AutoFarm entrada com progresso cheio — abandon+start+poll")
				abandonAndStart()
				pollQuestReset("reaccept")
				forceReaccept = false
			elseif cur0 and need0 and need0 == q.Count and cur0 < need0 then
				seenNotFull = true
			end
		end
		Panel.action(("Auto Farm: nível %d — alvo %s [Lv %d] a %s studs%s"):format(level, pick.Mob, pick.SpawnLevel, pick.Dist >= 0 and tostring(math.floor(pick.Dist)) or "?", q and "" or " (sem quest multi-mob, farmando direto)"))
		log(("AutoFarm pick level=%d mob=%s spawnLv=%d dist=%s quest=%s"):format(level, pick.Mob, pick.SpawnLevel, tostring(pick.Dist and math.floor(pick.Dist) or -1), tostring(q and q.Name)))
		local function qdone()
			if not q then
				return false
			end
			local titleQ = string.lower(questTitleText())
			if titleQ ~= "" and not string.find(titleQ, mobLower, 1, true) then
				return false
			end
			local cur, need, lbl = questProgress(q.Count)
			-- PATCH: 2026-12-30 (revisao2) need==q.Count garantido por
			-- questProgress(expectNeed); ramo "label estranho" removido (morto).
			if cur and need then
				Panel.action(("Auto Farm: %s %d/%d"):format(q.Mob, cur, need))
				if cur < need then
					seenNotFull = true
				end
				-- PATCH: 2026-12-30 so completa se progresso nao-cheio (ou mudanca
				-- de tupla pos-StartQuest) foi visto neste ciclo (antes o 8/8
				-- antigo fechava no tick 1).
				return (seenNotFull or seenChanged) and cur >= need
			end
			return false
		end
		local ok, why = farmUntil(qdone, "Auto Farm: " .. pick.Mob, {
			checkEvery = 5,
			burst = 1.6,
			maxTime = q and 420 or 120,
			useMode = true,
			matchNames = { mobLower },
			huntPos = pick.Pos,
			bringMob = true,
			radius = 400,
		})
		if ok and not AF.stop then
			task.wait(1)
		end
		if why == "needSubmerged" and not AF.stop then
			Panel.action("Auto Farm: jogador voltou à superfície — repetindo o portal submerso...")
			log("AutoFarm farmUntil needSubmerged -> re-travel portal")
			task.wait(1)
			continue
		end
		if not ok and not AF.stop then
			-- PATCH: 2026-12-30 (revisao2) timeout sem o cur andar vs a entrada
			-- => o label validado era de OUTRA quest (mesmo Count): forca
			-- abandon+start no proximo ciclo em vez de repetir os 420s.
			if q and preActiveCur ~= nil and why ~= "needSubmerged" then
				local curAfter = questProgress(q.Count)
				if curAfter == preActiveCur then
					forceReaccept = true
					log(("AutoFarm sem progresso no ciclo cur=%s parado — forceReaccept no proximo ciclo"):format(tostring(curAfter)))
				end
			end
			Panel.action("Auto Farm: tempo da quest esgotado, tentando de novo...")
			task.wait(1.5)
		end
	end
end

local function autoMasteryLoop()
	while AF.active and not AF.stop do
		if not alive() then
			Panel.action("Auto Mastery: aguardando renascer...")
			task.wait(1.5)
			continue
		end
		local tool = ensureFruitEquipped()
		if not tool then
			Panel.action("Auto Mastery: nenhuma fruta equipada/encontrada. Equipe a fruta.")
			break
		end
		local view = refresh(tool)
		local m = (view and view.Mastery) or 0
		Panel.action(("Auto Mastery: %s %s/600"):format(tool.Name, tostring(m)))
		if m >= 600 then
			Panel.action("Auto Mastery: fruta já está em 600 de maestria.")
			break
		end
		solveMastery(tool, { LevelId = "__mastery600__" }, { Needed = 600 })
	end
end

----------------------------------------------------------------------
-- interface VexHub (tab única: AutoFarm)
----------------------------------------------------------------------
local Window = Library:CreateWindow({
	Title = "VexHub",
	Desc = "Auto Fruit Puzzle",
	Image = "rbxassetid://5009915795",
})

local AutoFarmTab = Window:AddTab("AutoFarm")
local PuzzleSection = AutoFarmTab:AddLeftGroupbox("Auto Fruit Puzzle")

PuzzleSection:AddLabel("Analisa a fruta equipada e o seu nível, abre a Árvore de Habilidades no NPC Mysterious Scientist, farma quests e maestria e mostra tudo em uma janela de status separada.")

local statusLabel = PuzzleSection:AddLabel("Status: parado")

local suppressToggle = false
local function setToggle(t, v)
	if not t then
		return
	end
	suppressToggle = true
	pcall(function()
		t.SetStage(v)
	end)
	suppressToggle = false
end

local puzzleToggle = PuzzleSection:AddToggle("AutoFruitPuzzle", {
	Text = "Auto fruit Puzzle",
	Default = false,
	Callback = function(v)
		if suppressToggle then
			return
		end
		if v then
			if Run.active then
				return
			end
			Run.active = true
			Run.stop = false
			statusLabel:SetText("Status: analisando fruta e iniciando...")
			Run.thread = task.spawn(function()
				local ok, res = pcall(runAutoPuzzle)
				Run.active = false
				Run.stop = false
				if not ok then
					log("Erro: " .. tostring(res))
					pcall(function()
						Panel.action("Erro: " .. tostring(res))
					end)
					statusLabel:SetText("Status: erro (veja a janela de status)")
				elseif res then
					statusLabel:SetText("Status: 100% upgradada!")
				else
					statusLabel:SetText("Status: finalizado/aguardando")
				end
				setToggle(puzzleToggle, false)
			end)
		else
			if Run.active then
				Run.stop = true
				statusLabel:SetText("Status: parando com segurança...")
			end
		end
	end,
})

local FarmSection = AutoFarmTab:AddRightGroupbox("Auto Farm")

FarmSection:AddLabel("Farm por quests conforme o nível (módulo Quests + StartQuest). Maestria e quest de skill usam a fruta mesmo nos outros modos.")

local meleeLabel = FarmSection:AddLabel("Estilo de luta: —")
local fruitEqLabel = FarmSection:AddLabel("Fruta equipada: —")
local weaponEqLabel = FarmSection:AddLabel("Arma equipada: —")
local clickLabel = FarmSection:AddLabel("Click: ligado")

local function refreshCombatLabels()
	local names = equippedCategoryNames()
	meleeLabel:SetText("Estilo de luta: " .. names.Melee)
	fruitEqLabel:SetText("Fruta equipada: " .. names.Fruit)
	weaponEqLabel:SetText("Arma equipada: " .. names.Weapon)
	clickLabel:SetText("Click: " .. (FruitClickOn and "ligado" or "desligado"))
end

local combatValues = { "Auto (inteligente)", "Melee (estilo de luta)", "Fruit (fruta)", "Weapon (arma)" }

FarmSection:AddDropdown("CombatMode", {
	Text = "Usar no farm",
	Values = combatValues,
	Default = "Auto (inteligente)",
	Callback = function(v)
		if v == combatValues[2] then
			CombatMode = "Melee"
		elseif v == combatValues[3] then
			CombatMode = "Fruit"
		elseif v == combatValues[4] then
			CombatMode = "Weapon"
		else
			CombatMode = "Auto"
		end
		Panel.action("Modo de combate: " .. CombatMode)
		refreshCombatLabels()
	end,
})

local clickReady = false
FarmSection:AddToggle("FruitClick", {
	Text = "Click da fruta",
	Default = true,
	Callback = function(v)
		FruitClickOn = v == true
		refreshCombatLabels()
		if clickReady then
			Panel.action("Click VIM: " .. (FruitClickOn and "ligado" or "desligado (só remote + skills)"))
		end
	end,
})
clickReady = true

FarmSection:AddButton({
	Title = "Mostrar equipados",
	Callback = function()
		refreshCombatLabels()
		local n = equippedCategoryNames()
		Panel.action(("Equipados — Melee: %s | Fruta: %s | Arma: %s"):format(n.Melee, n.Fruit, n.Weapon))
	end,
})

refreshCombatLabels()

local afLabel = FarmSection:AddLabel("Auto Farm: parado")

local farmLoopKind = nil
local farmToggle, masteryToggle

local function stopFarm(kind, labelName)
	if AF.active and farmLoopKind == kind then
		AF.stop = true
		FarmStop.stop = true
		afLabel:SetText(labelName .. ": parando...")
		Panel.action(labelName .. " parando com segurança...")
	end
end

local function startFarm(kind, loopFn, labelName, runningText, selfToggle, otherToggle)
	if AF.active and farmLoopKind ~= kind then
		AF.stop = true
		FarmStop.stop = true
		setToggle(otherToggle, false)
		local waited = 0
		while AF.active and waited < 3 do
			task.wait(0.2)
			waited = waited + 0.2
		end
		if AF.active then
			log(labelName .. ": outro farm ainda parando — liga de novo em 1s")
			setToggle(selfToggle, false)
			return
		end
	end
	if AF.active then
		return
	end
	farmLoopKind = kind
	AF.active = true
	AF.stop = false
	FarmStop.stop = false
	refreshCombatLabels()
	afLabel:SetText(labelName .. ": " .. runningText)
	task.spawn(function()
		local ok, err = pcall(loopFn)
		AF.active = false
		farmLoopKind = nil
		FarmStop.stop = false
		if not ok then
			log(labelName .. " erro: " .. tostring(err))
			afLabel:SetText(labelName .. ": erro (veja F9)")
		else
			afLabel:SetText(labelName .. ": parado")
		end
		setToggle(selfToggle, false)
	end)
end

farmToggle = FarmSection:AddToggle("AutoFarm", {
	Text = "Auto Farm",
	Default = false,
	Callback = function(v)
		if suppressToggle then
			return
		end
		if v then
			startFarm("farm", autoFarmLoop, "Auto Farm", "farmando...", farmToggle, masteryToggle)
		else
			stopFarm("farm", "Auto Farm")
		end
	end,
})

masteryToggle = FarmSection:AddToggle("AutoMastery", {
	Text = "Auto Mastery 600",
	Default = false,
	Callback = function(v)
		if suppressToggle then
			return
		end
		if v then
			startFarm("mastery", autoMasteryLoop, "Auto Mastery", "farmando maestria...", masteryToggle, farmToggle)
		else
			stopFarm("mastery", "Auto Mastery")
		end
	end,
})
