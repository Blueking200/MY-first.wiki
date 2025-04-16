<rosieArtifact title="Create Header Component">
<rosieCreate file="Header.js">
<![CDATA[
import React from 'react';

export function Header({ user, onLogout, onNavigate }) {
  return (
    <header className="app-header">
      <div className="logo">FortDuty</div>
      <nav className="nav-menu">
        <button onClick={() => onNavigate('feed')}>Home</button>
        <button onClick={() => onNavigate('profile')}>Profile</button>
      </nav>
      <div className="user-section">
        <span className="username">{user.username}</span>
        <div className="profile-pic">
          <img src={`https://picsum.photos/id/${user.id}/50/50`} alt="Profile" />
        </div>
        <button onClick={onLogout} className="logout-btn">Logout</button>
      </div>
    </header>
  );
}
]]>
</rosieCreate>
</rosieArtifact>