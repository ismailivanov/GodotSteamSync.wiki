## Installing Godot Steam Addon

![image](https://github.com/user-attachments/assets/866dde22-552a-4fa1-8fb3-8da966cbc2df)

You must first download the [GodotSteam plugin](https://godotengine.org/asset-library/asset/2445) _NOTE: !! This is for Godot 4.1 to Godot 4.3 !!_.

## Import GodotSteamSync to addon folder.
![image](https://github.com/user-attachments/assets/8e9a4306-4afa-4e03-a685-b151591a65e9)

Don't forget to activate the plugin.
![image](https://github.com/user-attachments/assets/55330824-19e2-4cf7-afe0-230fc2fb5c17)


Restart the Project after downloading.

## Starting the game

![image](https://github.com/user-attachments/assets/358d64b2-5597-43da-b3e9-56ffcf030269)

You can start the game from MainMenu scene. You can test the example project with this.

## Setting your own Player and Scene.
![image](https://github.com/user-attachments/assets/236fc11c-b5f5-4d0d-bd5a-d6a4f0f9d5dc)
![image](https://github.com/user-attachments/assets/7faccde7-1172-4ff2-a0c8-0594b2dc3e41)

You must set your own player from the NetworkManager script.
***
![image](https://github.com/user-attachments/assets/e9d7c8d7-089d-423e-b44c-a631f3cfd293)
![image](https://github.com/user-attachments/assets/357252e3-9dd6-4d8f-9d92-2a05d8513f92)

Inside the lobby script in the start button signal, you can set which scene the start button will go.

You need to spawn players in the scene you will go to and determine who owns it. You can look at the `test.gd` script in the example project.

* **3D**
```gdscript
func _ready():
	for player in NetworkManager.LOBBY_MEMBERS.size():
		var instance_player : Node = NetworkManager.player.instantiate()
		instance_player.name = str(NetworkManager.LOBBY_MEMBERS[player]["steam_id"])
		instance_player.transform.origin = $SpawnPos.transform.origin + Vector3(player,0,0)
		$Players.add_child(instance_player)
		if instance_player.name == str(NetworkManager.STEAM_ID):
			instance_player.make_owner()
		NetworkManager.GAME_STARTED = true
```
* **2D**
```gdscript
func _ready():
	for player in NetworkManager.LOBBY_MEMBERS.size():
		var instance_player : Node = NetworkManager.player.instantiate()
		instance_player.name = str(NetworkManager.LOBBY_MEMBERS[player]["steam_id"])
		instance_player.global_position = $SpawnPos.global_position + Vector2(player,0)
		$Players.add_child(instance_player)
		if instance_player.name == str(NetworkManager.STEAM_ID):
			instance_player.make_owner()
		NetworkManager.GAME_STARTED = true

```
These codes will spawn players in the lobby, on the scene, and whichever one spawns with your SteamID will be owned by you.

![image](https://github.com/user-attachments/assets/7b0831dd-1cc5-4030-ac7c-c1da44ff6cb5)

You must add a Players node to your scene, all players will spawn in it. !!! **_Remember _**!!! The Players node must be in the centre of the scene.
SpawnPos is the position where players will spawn.

![image](https://github.com/user-attachments/assets/1e593c41-f6ca-462d-bff0-4f354c1231f1)

The `make_owner `function makes the player your player. Creating an `IS_OWNER `variable inside your player allows you to check whether this player belongs to you or not.