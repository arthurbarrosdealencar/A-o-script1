--========================================================--
-- 🖱️ LOGO + MENU RP ARRASTÁVEIS
--========================================================--

--========================================================--
-- 🎭 ARRASTAR LOGO
--========================================================--

local logoDragging = false
local logoDragStart
local logoStartPosition
local logoMoveInput

rpToggle.InputBegan:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		logoDragging = true

		logoDragStart = input.Position
		logoStartPosition = rpToggle.Position

	end

end)

rpToggle.InputEnded:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		logoDragging = false

	end

end)

UserInputService.InputChanged:Connect(function(input)

	if not logoDragging then
		return
	end

	if input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch then

		logoMoveInput = input

		local delta = logoMoveInput.Position - logoDragStart

		rpToggle.Position = UDim2.new(

			logoStartPosition.X.Scale,
			logoStartPosition.X.Offset + delta.X,

			logoStartPosition.Y.Scale,
			logoStartPosition.Y.Offset + delta.Y

		)

	end

end)

--========================================================--
-- 📋 ARRASTAR MENU
--========================================================--

local rpDragging = false
local rpDragStart
local rpStartPosition

rpTitle.InputBegan:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		rpDragging = true

		rpDragStart = input.Position
		rpStartPosition = rpMenu.Position

	end

end)

rpTitle.InputEnded:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		rpDragging = false

	end

end)

UserInputService.InputChanged:Connect(function(input)

	if not rpDragging then
		return
	end

	if input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch then

		local delta = input.Position - rpDragStart

		rpMenu.Position = UDim2.new(

			rpStartPosition.X.Scale,
			rpStartPosition.X.Offset + delta.X,

			rpStartPosition.Y.Scale,
			rpStartPosition.Y.Offset + delta.Y

		)

	end

end)

--========================================================--
-- 🎭 FIM ARRASTÁVEL
--========================================================--

--========================================================--
-- 🖱️ LOGO + MENU RP ARRASTÁVEIS
--========================================================--

--========================================================--
-- 🎭 ARRASTAR LOGO
--========================================================--

local logoDragging = false
local logoDragStart
local logoStartPosition
local logoIgnorarClique = false

rpToggle.InputBegan:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		logoDragging = true
		logoIgnorarClique = false

		logoDragStart = input.Position
		logoStartPosition = rpToggle.Position

	end

end)

rpToggle.InputEnded:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		logoDragging = false

	end

end)

UserInputService.InputChanged:Connect(function(input)

	if not logoDragging then
		return
	end

	if input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch then

		local delta = input.Position - logoDragStart

		-- Detecta se realmente houve movimento
		if math.abs(delta.X) > 5 or math.abs(delta.Y) > 5 then
			logoIgnorarClique = true
		end

		rpToggle.Position = UDim2.new(

			logoStartPosition.X.Scale,
			logoStartPosition.X.Offset + delta.X,

			logoStartPosition.Y.Scale,
			logoStartPosition.Y.Offset + delta.Y

		)

	end

end)

--========================================================--
-- 📋 ARRASTAR MENU PELO TÍTULO
--========================================================--

local rpDragging = false
local rpDragStart
local rpStartPosition

rpTitle.InputBegan:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		rpDragging = true

		rpDragStart = input.Position
		rpStartPosition = rpMenu.Position

	end

end)

rpTitle.InputEnded:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then

		rpDragging = false

	end

end)

UserInputService.InputChanged:Connect(function(input)

	if not rpDragging then
		return
	end

	if input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch then

		local delta = input.Position - rpDragStart

		rpMenu.Position = UDim2.new(

			rpStartPosition.X.Scale,
			rpStartPosition.X.Offset + delta.X,

			rpStartPosition.Y.Scale,
			rpStartPosition.Y.Offset + delta.Y

		)

	end

end)

--========================================================--
-- 🎭 FIM DO SISTEMA ARRASTÁVEL
--========================================================--
