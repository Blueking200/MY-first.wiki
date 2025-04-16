<rosieArtifact title="Create Feed Component">
<rosieCreate file="Feed.js">
<![CDATA[
import React, { useState } from 'react';

export function Feed({ user }) {
  const [gameMatches, setGameMatches] = useState([
    { id: 1, type: 'Battle Royale', map: 'Desert Storm', players: 100, status: 'Open' },
    { id: 2, type: 'Team Deathmatch', map: 'Urban City', players: 24, status: 'In Progress' },
    { id: 3, type: 'Capture the Flag', map: 'Forest Outpost', players: 32, status: 'Open' }
  ]);
  
  return (
    <div className="game-feed">
      <h2>Available Matches</h2>
      
      <div className="match-filter">
        <button className="filter-btn active">All Matches</button>
        <button className="filter-btn">Battle Royale</button>
        <button className="filter-btn">Team Deathmatch</button>
        <button className="filter-btn">Capture the Flag</button>
      </div>
      
      <div className="match-list">
        {gameMatches.map(match => (
          <div key={match.id} className="match-card">
            <div className="match-type">{match.type}</div>
            <div className="match-details">
              <div className="match-map">Map: {match.map}</div>
              <div className="match-players">Players: {match.players}</div>
            </div>
            <div className={`match-status ${match.status === 'Open' ? 'open' : 'in-progress'}`}>
              {match.status}
            </div>
            <button className="join-btn" disabled={match.status !== 'Open'}>
              {match.status === 'Open' ? 'Join Match' : 'Spectate'}
            </button>
          </div>
        ))}
      </div>
    </div>
  );
}
]]>
</rosieCreate>
</rosieArtifact>