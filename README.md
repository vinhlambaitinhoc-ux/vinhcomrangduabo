Add money

function M.AddCash(player, amount)

local data Profiles[player.Userid]

if not data then return end

data.Cash amount

end

Get current money

function M.GetCash(player)

local data Profiles[player.userid]

if not data then return end

return data.Cash

end

return M
