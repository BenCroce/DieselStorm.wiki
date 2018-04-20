
Create new Tanks > Light Hover Tank
Set values. A good example is: 
Add TankInputController and LightHoverTankMovementBehaviour to GameObject
Add reference of LightHoverTankMovementBehaviour to “Movement” in TankInputController.
Add reference of earlier created LightTankHoverScriptable to “Forces” in LightTankHoverMovementBehaviour
Add transform reference for Steer Guide. Main camera is a good option.
Set positions for hover balancing raycasts. A good example is: 
Test functionality in play mode
