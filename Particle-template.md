```lua
--[[
    This file is a Particle example for the NosGa Engine.
	
	NosGa Engine Copyright (c) 2019-2020 NosPo Studio

    The NosGa Engine is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    The NosGa Engine is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with the NosGa Engine.  If not, see <https://www.gnu.org/licenses/>.
]]

local global = ...

ParticleTemplate = {}
ParticleTemplate.__index = ParticleTemplate

function ParticleTemplate.init(this) --will calles when the gameObject become loaded/reloaded.
	--global.log("ParticleTemplate: init")
end

function ParticleTemplate.new(args)
	--===== gameObject definition =====--
	args = args or {}
	args.name = "ParticleTemplate"
	args.color = 0x999999
	
	--===== default stuff =====--
	local this = global.parent.Particle.new(args)
	this = setmetatable(this, ParticleTemplate)
	
	--===== init =====--
	local pa = global.ut.parseArgs
	
	this.gameObject:addRigidBody({g = -10})
	
	--this.name = pa(args.name, "ParticleTemplate")
	
	--===== global functions =====--
	
	
	--===== default functions =====--
	this.start = function(this) --will called everytime a new object of the gameObject is created.
		
	end
	
	this.stop = function(this) --will called when gameObject object becomes deloaded (e.g. out of screen)
		
	end
	
	this.update = function(this, dt, ra) --will called on every game tick.
		local speed = 10
		local x = 0
		if math.random() > .5 then
			x = math.random()
		else
			x = -math.random()
		end
		
		if dt > global.conf.maxTickTime then
			global.log(dt, global.dt)
		end
		
		this.gameObject:move(x *speed *dt, 0)
	end
	
	this.draw = function(this) --will called every time the gameObject will drawed.
		
	end
	
	this.clear = function(this, acctual) --will called when the sntity graphics are removed.
		
	end
	
	this.activate = function(this) --will called when the gameObject get activated by player or signal (not implemented yet).
		
	end
	
	return this
end

return ParticleTemplate
```