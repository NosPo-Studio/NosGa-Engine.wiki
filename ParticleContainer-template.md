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

ParticleContainerTemplate = {}
ParticleContainerTemplate.__index = ParticleContainerTemplate

function ParticleContainerTemplate.init(this) --will calles when the gameObject become loaded/reloaded.
	--global.log("ParticleContainerTemplate: init")
end

function ParticleContainerTemplate.new(args)
	--===== gameObject definition =====--
	args = args or {}
	args.type = 1
	args.color = 0x666666
	
	--===== default stuff =====--
	local this = global.parent.ParticleContainer.new(args)
	this = setmetatable(this, ParticleContainerTemplate)
	
	--===== init =====--
	local pa = global.ut.parseArgs
	
	this.particle = "ParticleTemplate"
	
	--===== global functions =====--
	
	--===== default functions =====--
	this.start = function(this) --will called everytime a new object of the gameObject is created.
		this:addParticle(this.particle, 10, 10)
		this:addParticle(this.particle, 12, 10)
		this:addParticle(this.particle, 14, 10)
	end
	
	this.stop = function(this) --will called when gameObject object becomes deloaded (e.g. out of screen)
		
	end
	
	this.update = function(this, dt, ra) --will called on every game tick.
		
	end
	
	this.draw = function(this) --will called every time the gameObject will drawed.
		
	end
	
	this.clear = function(this, acctual) --will called when the sntity graphics are removed.
		
	end
	
	this.activate = function(this) --will called when the gameObject get activated by player or signal (not implemented yet).
		
	end
	
	return this
end

return ParticleContainerTemplate
```