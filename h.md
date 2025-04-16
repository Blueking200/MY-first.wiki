<rosieArtifact title="Create Profile Component">
<rosieCreate file="Profile.js">
<![CDATA[
import React, { useState } from 'react';

export function Profile({ user }) {
  const [activeTab, setActiveTab] = useState('stats');
  
  // Mock achievements data
  const achievements = [
    { id: 1, name: 'First Blood', description: 'Get your first kill', completed: true, icon: '🎯' },
    { id: 2, name: 'Survivalist', description: 'Survive for 5 minutes', completed: true, icon: '⏱️' },
    { id: 3, name: 'Sharpshooter', description: 'Get 10 headshots in one match', completed: false, icon: '🔫' },
    { id: 4, name: 'Victory Royale', description: 'Win a battle royale match', completed: false, icon: '👑' },
    { id: 5, name: 'Team Player', description: 'Revive 5 teammates', completed: false, icon: '🤝' }
  ];
  
  // Mock loadout/customization options
  const weapons = [
    { id: 1, name: 'Combat Rifle', damage: 35, range: 70, unlocked: true },
    { id: 2, name: 'Tactical Shotgun', damage: 80, range: 20, unlocked: true },
    { id: 3, name: 'Sniper Rifle', damage: 105, range: 100, unlocked: false },
    { id: 4, name: 'SMG', damage: 18, range: 40, unlocked: true },
  ];
  
  const characters = [
    { id: 1, name: 'Soldier', health: 100, speed: 80, unlocked: true },
    { id: 2, name: 'Scout', health: 75, speed: 100, unlocked: true },
    { id: 3, name: 'Tank', health: 150, speed: 60, unlocked: false },
  ];

  return (
    <div className="profile-container">
      <div className="profile-header">
        <div className="profile-avatar">
          <img src={`https://picsum.photos/id/${user.id}/150/150`} alt="Profile" />
        </div>
        <div className="profile-info">
          <h2>{user.username}</h2>
          <div className="profile-stats-summary">
            <div className="stat">
              <span className="stat-label">Level</span>
              <span className="stat-value">{user.level}</span>
            </div>
            <div className="stat">
              <span className="stat-label">XP</span>
              <span className="stat-value">{user.xp}/1000</span>
            </div>
          </div>
        </div>
      </div>
      
      <div className="profile-tabs">
        <button 
          className={`tab-button ${activeTab === 'stats' ? 'active' : ''}`}
          onClick={() => setActiveTab('stats')}
        >
          Stats
        </button>
        <button 
          className={`tab-button ${activeTab === 'achievements' ? 'active' : ''}`}
          onClick={() => setActiveTab('achievements')}
        >
          Achievements
        </button>
        <button 
          className={`tab-button ${activeTab === 'loadout' ? 'active' : ''}`}
          onClick={() => setActiveTab('loadout')}
        >
          Loadout
        </button>
      </div>
      
      <div className="profile-content">
        {activeTab === 'stats' && (
          <div className="stats-panel">
            <h3>Battle Statistics</h3>
            <div className="stats-grid">
              <div className="stat-card">
                <div className="stat-card-value">0</div>
                <div className="stat-card-label">Matches Played</div>
              </div>
              <div className="stat-card">
                <div className="stat-card-value">0</div>
                <div className="stat-card-label">Wins</div>
              </div>
              <div className="stat-card">
                <div className="stat-card-value">0</div>
                <div className="stat-card-label">Kills</div>
              </div>
              <div className="stat-card">
                <div className="stat-card-value">0</div>
                <div className="stat-card-label">K/D Ratio</div>
              </div>
              <div className="stat-card">
                <div className="stat-card-value">0</div>
                <div className="stat-card-label">Headshots</div>
              </div>
              <div className="stat-card">
                <div className="stat-card-value">0m</div>
                <div className="stat-card-label">Avg. Survival Time</div>
              </div>
            </div>
          </div>
        )}
        
        {activeTab === 'achievements' && (
          <div className="achievements-panel">
            <h3>Achievements</h3>
            <div className="achievements-list">
              {achievements.map(achievement => (
                <div key={achievement.id} className={`achievement-card ${achievement.completed ? 'completed' : 'locked'}`}>
                  <div className="achievement-icon">{achievement.icon}</div>
                  <div className="achievement-details">
                    <div className="achievement-name">{achievement.name}</div>
                    <div className="achievement-description">{achievement.description}</div>
                  </div>
                  <div className="achievement-status">
                    {achievement.completed ? '✓' : '🔒'}
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}
        
        {activeTab === 'loadout' && (
          <div className="loadout-panel">
            <h3>Character Selection</h3>
            <div className="character-selection">
              {characters.map(character => (
                <div key={character.id} className={`character-card ${character.unlocked ? '' : 'locked'}`}>
                  <div className="character-image">
                    {character.unlocked ? character.name[0] : '🔒'}
                  </div>
                  <div className="character-details">
                    <div className="character-name">{character.name}</div>
                    <div className="character-stats">
                      <div className="character-stat">HP: {character.health}</div>
                      <div className="character-stat">Speed: {character.speed}</div>
                    </div>
                  </div>
                  <button 
                    className="character-select-btn"
                    disabled={!character.unlocked}
                  >
                    {character.unlocked ? 'Select' : 'Locked'}
                  </button>
                </div>
              ))}
            </div>
            
            <h3>Weapon Selection</h3>
            <div className="weapon-selection">
              {weapons.map(weapon => (
                <div key={weapon.id} className={`weapon-card ${weapon.unlocked ? '' : 'locked'}`}>
                  <div className="weapon-name">{weapon.name}</div>
                  <div className="weapon-stats">
                    <div className="weapon-stat">Damage: {weapon.damage}</div>
                    <div className="weapon-stat">Range: {weapon.range}</div>
                  </div>
                  <button 
                    className="weapon-select-btn"
                    disabled={!weapon.unlocked}
                  >
                    {weapon.unlocked ? 'Equip' : 'Locked'}
                  </button>
                </div>
              ))}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
]]>
</rosieCreate>
</rosieArtifact>