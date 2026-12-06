SpaceFight

SpaceFight is a 3D, web-based space combat game where the player pilots a spaceship in a duel against an enemy AI. The objective is to outmaneuver and destroy the opponent using a combination of precise mouse controls and strategic shooting.

Features

The game is built using the Three.js engine, rendering a fully 3D space environment with a dynamic skybox, complex lighting, and animated 3D models. The player controls a spaceship that can be moved forward and backward using the keyboard, while the direction of flight is controlled by moving the mouse. A pointer lock API is used to capture the mouse movements, allowing for smooth and unrestricted rotation of the ship.

The player can fire rockets by pressing the spacebar. The projectiles travel in a straight line based on the ship's current orientation. The enemy AI, which spawns at a distance, actively pursues the player and fires its own rockets. The game includes a collision detection system that handles both the player's and the enemy's rockets, as well as the collisions between the player and the enemy's projectiles.

Technical Challenges and Solutions

The most significant technical challenge was achieving a perfectly smooth and responsive mouse control system. This required implementing the Pointer Lock API and carefully tuning the rotation sensitivity to ensure that the ship responded accurately to the player's movements without causing motion sickness. Handling the asynchronous nature of the mouse events and applying the rotation to the ship's container in the animation loop required a deep understanding of Three.js and event handling.

Another major challenge was the enemy AI logic. The AI needed to constantly calculate the vector between itself and the player to steer toward the player's position. It also needed to determine the correct orientation to fire its rockets. Debugging the syntax of this logic, particularly the calculations for the enemy's flight path and shooting mechanism, was a complex process that required careful problem-solving.

Development Notes and Credits

The foundational knowledge of the Three.js engine, including scene setup, lighting, and basic model loading, was acquired through a YouTube tutorial. Building upon this foundation, the implementation of the game mechanics, the mouse control system, the enemy AI, and the collision logic were completed with the assistance of AI tools.

AI was utilized as a debugging partner and a coding companion. It provided crucial support in explaining complex mathematical concepts for 3D rotations, debugging syntax errors in the enemy logic, and helping to refine the overall control scheme. The game's visual styling and lighting setup were also developed with AI assistance to achieve a polished and immersive atmosphere.

The core idea of the game, the architecture of the player and enemy interactions, and the final implementation of the gameplay loop were executed by the project author. This project demonstrates a strong ability to integrate complex user input systems, develop functional AI behavior, and build an engaging 3D experience.
