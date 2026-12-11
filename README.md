# GAME_PROGRAM – EXERCISE 04
## Attach Rifle to Character and Implement Bullet Spawn

### 1. Aim
To attach a rifle to a 3D character in Unreal Engine and implement bullet spawning from the rifle when the player fires.

### 2. Software Requirements
- Unreal Engine 5
- Blueprint Visual Scripting
- 3D Character Mesh
- Rifle Mesh
- Bullet Blueprint

### 3. Concepts Used
- **Socket:** Attaches the rifle to the character's hand.
- **Blueprint:** Implements the firing mechanism.
- **Spawn Actor:** Creates a bullet during firing.
- **Transform:** Determines the bullet's spawn location and direction.
- **Projectile Movement:** Controls bullet movement.

### 4. Procedure

1. Import the 3D character and rifle models into Unreal Engine.
2. Open the character's Skeleton and create a socket on the right-hand bone.
3. Attach the rifle mesh to the hand socket.
4. Create a Bullet Blueprint with collision and projectile movement components.
5. Open the character Blueprint and implement the firing event.
6. Use the rifle's muzzle location as the bullet spawn location.
7. Use the muzzle rotation to determine the bullet's direction.
8. Use the `Spawn Actor from Class` node to spawn the bullet.
9. Configure the projectile speed and collision properties.
10. Run the game and test the firing mechanism.

### 5. Blueprint Implementation

**3D Character with Rifle**

![3D Character with Rifle](https://github.com/user-attachments/assets/3581b7a1-d6e7-4051-9c83-3a3cc4351b8c)

**Character Blueprint – Bullet Spawn**

![Character Blueprint](https://github.com/user-attachments/assets/85f67fc1-432d-4815-b350-96eab686e007)

### 6. Expected Output

- Rifle is attached to the character's hand.
- Rifle moves along with the character.
- Bullets spawn from the rifle when the player fires.
- Bullets travel in the direction of the rifle's muzzle.

### 7. Result

Thus, the rifle was successfully attached to the 3D character, and the bullet spawning mechanism was implemented using Unreal Engine Blueprint Visual Scripting.
