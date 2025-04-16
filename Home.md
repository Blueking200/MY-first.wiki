Welcome to the MY-first wiki!<rosieArtifact title="Add Currency and Store System">
<rosieCreate file="Store.js">
<![CDATA[
import React, { useState } from 'react';

export function Store({ user, onPurchase }) {
  const [activeCategory, setActiveCategory] = useState('skins');
  
  // Mock store items
  const storeItems = {
    skins: [
      { id: 's1', name: 'Elite Soldier', price: 800, description: 'Premium military outfit', image: '🥷' },
      { id: 's2', name: 'Arctic Sniper', price: 1200, description: 'Winter camo for stealth operations', image: '❄️' },
      { id: 's3', name: 'Urban Tactical', price: 650, description: 'City combat gear', image: '🏙️' },
      { id: 's4', name: 'Desert Ops', price: 700, description: 'Sand-colored combat suit', image: '🏜️' }
    ],
    weapons: [
      { id: 'w1', name: 'Golden Rifle', price: 1500, description: 'Gold-plated assault rifle', image: '🔫' },
      { id: 'w2', name: 'Plasma Shotgun', price: 2000, description: 'Futuristic close-range weapon', image: '⚡' },
      { id: 'w3', name: 'Shadow Blade', price: 1000, description: 'Stealth melee weapon', image: '🗡️' },
      { id: 'w4', name: 'Heavy Artillery', price: 3000, description: 'Explosive launcher with area damage', image: '💥' }
    ],
    emotes: [
      { id: 'e1', name: 'Victory Dance', price: 300, description: 'Show off your win', image: '🕺' },
      { id: 'e2', name: 'Applause', price: 200, description: 'Clap for your teammates', image: '👏' },
      { id: 'e3', name: 'Rage Quit', price: 250, description: 'Express your frustration', image: '😡' },
      { id: 'e4', name: 'Salute', price: 150, description: 'Show respect to fallen players', image: '🫡' }
    ],
    boosts: [
      { id: 'b1', name: 'XP Booster', price: 500, description: 'Earn 2x XP for 1 hour', image: '⏫' },
      { id: 'b2', name: 'Currency Booster', price: 800, description: 'Earn 2x coins for 1 hour', image: '💰' },
      { id: 'b3', name: 'Health Pack', price: 300, description: 'Start matches with 25% more health', image: '❤️' },
      { id: 'b4', name: 'Ammo Supply', price: 400, description: 'Start matches with extra ammo', image: '🔋' }
    ]
  };

  const handlePurchase = (item) => {
    if (user.coins < item.price) {
      alert('Not enough coins!');
      return;
    }
    onPurchase(item);
  };

  return (
    <div className="store-container">
      <div className="store-header">
        <h2>In-Game Store</h2>
        <div className="user-coins">
          <span className="coin-icon">💰</span>
          <span className="coin-amount">{user.coins || 0}</span>
          <button className="buy-coins-btn">Buy Coins</button>
        </div>
      </div>
      
      <div className="store-categories">
        <button 
          className={`category-btn ${activeCategory === 'skins' ? 'active' : ''}`}
          onClick={() => setActiveCategory('skins')}
        >
          Character Skins
        </button>
        <button 
          className={`category-btn ${activeCategory === 'weapons' ? 'active' : ''}`}
          onClick={() => setActiveCategory('weapons')}
        >
          Weapon Skins
        </button>
        <button 
          className={`category-btn ${activeCategory === 'emotes' ? 'active' : ''}`}
          onClick={() => setActiveCategory('emotes')}
        >
          Emotes
        </button>
        <button 
          className={`category-btn ${activeCategory === 'boosts' ? 'active' : ''}`}
          onClick={() => setActiveCategory('boosts')}
        >
          Boosts
        </button>
      </div>
      
      <div className="store-items">
        {storeItems[activeCategory].map(item => (
          <div key={item.id} className="store-item">
            <div className="item-image">{item.image}</div>
            <div className="item-info">
              <div className="item-name">{item.name}</div>
              <div className="item-description">{item.description}</div>
              <div className="item-price">
                <span className="coin-icon">💰</span>
                <span>{item.price}</span>
              </div>
            </div>
            <button 
              className="purchase-btn"
              onClick={() => handlePurchase(item)}
              disabled={user.coins < item.price}
            >
              {user.coins >= item.price ? 'Purchase' : 'Not Enough Coins'}
            </button>
          </div>
        ))}
      </div>
      
      <div className="premium-banner">
        <div className="premium-content">
          <h3>Premium Battle Pass</h3>
          <p>Get exclusive skins, more coins and special perks!</p>
          <button className="premium-btn">Get Premium - $9.99</button>
        </div>
      </div>
    </div>
  );
}
]]>
</rosieCreate>
</rosieArtifact>