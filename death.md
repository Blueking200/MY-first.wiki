<rosieArtifact title="Basic FPS Game Structure">
<rosieEdit file="main.js">
<![CDATA[
<<<<<<< HEAD
// Empty Code
=======
import React from 'react';
import ReactDOM from 'react-dom';
import { Game } from 'Game';

// Mount the React application
ReactDOM.createRoot(document.getElementById('renderDiv')).render(<Game />);
>>>>>>> updated
]]>
</rosieEdit>

<rosieCreate file="Game.js">
<![CDATA[
import React, { useState } from 'react';
import { Canvas } from '@react-three/fiber';
import { GameMenu } from 'GameMenu';
import { GameWorld } from 'GameWorld';

export function Game() {
  const [gameState, setGameState] = useState('menu'); // menu, playing, gameover
  const [playerProfile, setPlayerProfile] = useState({
    username: 'Player1',
    level: 1,
    xp: 0,
    avatarId: 1
  });
  
  const startGame = () => {
    setGameState('playing');
  };
  
  const endGame = (score) => {
    // Update player profile with new XP
    setPlayerProfile(prev => ({
      ...prev,
      xp: prev.xp + score,
      level: Math.floor((prev.xp + score) / 1000) + 1
    }));
    setGameState('gameover');
  };
  
  const returnToMenu = () => {
    setGameState('menu');
  };
  
  return (
    <div className="game-container">
      {gameState === 'menu' && (
        <GameMenu 
          onStart={startGame} 
          playerProfile={playerProfile}
          setPlayerProfile={setPlayerProfile}
        />
      )}
      
      {gameState === 'playing' && (
        <Canvas>
          <GameWorld 
            playerProfile={playerProfile}
            onGameOver={endGame} 
          />
        </Canvas>
      )}
      
      {gameState === 'gameover' && (
        <div className="game-over">
          <h2>Game Over</h2>
          <p>XP Gained: {Math.floor(Math.random() * 100)}</p>
          <p>Current Level: {playerProfile.level}</p>
          <button onClick={returnToMenu}>Return to Menu</button>
        </div>
      )}
    </div>
  );
}
]]>
</rosieCreate>
</rosieArtifact>