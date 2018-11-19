# ModulePartVariantsEx
This is an addon that extends the functionality of ModulePartVariants

### Syntax
    MODULE {
    	name = ModulePartVariants
    
    	VARIANT {
    		EXTRA_INFO {
    			Resource/(name) = (amount) or none
    			(module name)/(module field) = (value)
    		}
    	}
    }

### Notes
* This uses lazy/cumulative processing, so you may stack multiple ModulePartVariants to separate features, but keep in mind that you will need to undo the changes made in a different variant if that is the desired behavior
* Any persistent field for any module may be set, both stock and otherwise
* Resources will be added if they don't exist yet or removed if set to = none
* If you need to alter an aspect of a PartModule that is not available through its fields, please let me know

### Examples
<details><summary>Resource Selector</summary><p>

    MODULE {
    	name = ModulePartVariants
    
    	VARIANT {
    		name = LF
    		EXTRA_INFO {
    			Resource/LiquidFuel = 400
    			Resource/Oxidizer = none
    		}
    	}
    	VARIANT {
    		name = LFO
    		EXTRA_INFO {
    			Resource/LiquidFuel = 180
    			Resource/Oxidizer = 220
    		}
    	}
    }
</p></details>
<details><summary>Optional Battery</summary><p>

    MODULE {
    	name = ModulePartVariants
    
    	VARIANT {
    		name = Basic
    		cost = 100
    		mass = 0.01
    		EXTRA_INFO {
    			Resource/ElectricCharge = none
    		}
    	}
    	VARIANT {
    		name = BatteryIncluded
    		cost = 1100
    		mass = 0.06
    		EXTRA_INFO {
    			Resource/ElectricCharge = 1000
    		}
    	}
    }
</p></details>
<details><summary>More Torque</summary><p>

    MODULE {
    	name = ModulePartVariants
    
    	VARIANT {
    		name = Basic
    		cost = 1000
    		mass = 0.1
    		EXTRA_INFO {
    			ModuleReactionWheel/PitchTorque = 15
    			ModuleReactionWheel/YawTorque = 15
    			ModuleReactionWheel/RollTorque = 15
    		}
    	}
    	VARIANT {
    		name = HeavyTorque
    		cost = 2000
    		mass = 0.2
    		EXTRA_INFO {
    			ModuleReactionWheel/PitchTorque = 30
    			ModuleReactionWheel/YawTorque = 30
    			ModuleReactionWheel/RollTorque = 30
    		}
    	}
    }
</p></details>