# -elpropio-codes

-- elpropio codes
-- Steal a Brainrot

local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")

print("elpropio codes iniciado")

TextChatService.MessageReceived:Connect(function(message)
    local text = message.Text

    local codigo = text:match("[Cc][Oo][Dd][Ee]%s*[:%-]?%s*([%w_%-]+)")

    if codigo then
        print("Código detectado: " .. codigo)
    end
end)
