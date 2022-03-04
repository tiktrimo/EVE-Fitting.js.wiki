Welcome to the EVE-Fitting.js wiki!

If you have any problems/suggestions please [read](https://github.com/tiktrimo/EVE-Fitting.js/wiki/Github-Issue-Interface) and report the problem on [Github Issues Interface](https://github.com/tiktrimo/EVE-Fitting.js/issues)

# Starting simulation
You need both blue+red fits to start the simulation. Press highlighted button to start the simulation. If you want to restart the simulation press button next to the simulation start button.<br>
![](https://github.com/tiktrimo/EVE-Fitting.js/blob/master/DOCS/simulationStart.png)

# Changing position/velocity
Drag n drop to change position/velocity of the ship. Buttons above canvas change the viewport's position/zoom <br>
![](https://github.com/tiktrimo/EVE-Fitting.js/blob/master/DOCS/moveCanvas.gif)
![](https://github.com/tiktrimo/EVE-Fitting.js/blob/master/DOCS/canvasButtons.gif)

# Stats for nerds(Not stable)
You can see how the turret accuracy/ missile damage modifier is calculated. Click the arrow under the canvas to show stats.<br>
**Sometimes math expressions get mixed up. In this case close and reopen the panel to fix the bug**<br>
![](https://github.com/tiktrimo/EVE-Fitting.js/blob/master/DOCS/statsForNerds.gif)

# Implemented modules
Overload is not implemented yet. 
High Slot| Note|
--- | --- |
Hybrid Turrets|  | 
Projectile Turrets |  | 
Energy turrets |  | 
Missile Launcher | Missile hits the target immediately | 

Mid Slot| Note|
--- | --- |
Hull Repairers| | 
Micro Warp Drive| | 
Afterburners| | 
Shield Boosters| | 
Shield Hardeners| | 
Target Painters| |
Statis Webifier| |
Statis Grappler| |
Tracking Disruptors| |
Guidance Disruptors| |


Low Slot| Note|
--- | --- |
Armor Repairers|  | 
Armor Hardeners| |
Reactive Armor Hardeners| Only working as uniform armor hardener |

# Drones
Drones are weird. The drone's turret accuracy is modified as below. This is only speculation. far from official gameplay
Situation| Modifier Value|
--- | --- |
Target Velocity < Drone Orbit Velocity |1|
Drone Orbit Velocity < Target Velocity < Drone MWD Velocity | Linear decrease |
Drone MWD Velocity < Target Velocity |0.01|


