<rosieArtifact title="Fix CSS import in main.js">
<rosieEdit file="main.js">
<![CDATA[
<<<<<<< HEAD
import React from 'react';
import ReactDOM from 'react-dom';
import { App } from 'App';
// Mount the React application
ReactDOM.createRoot(document.getElementById('renderDiv')).render(<App />);
=======
import React from 'react';
import ReactDOM from 'react-dom';
import { App } from 'App';

// Create a style element and append the CSS
const styleElement = document.createElement('style');
styleElement.textContent = `
/* Global Styles */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Roboto', 'Segoe UI', Arial, sans-serif;
}

:root {
  --primary: #3a7bd5;
  --primary-dark: #2a5db0;
  --secondary: #ff6b6b;
  --text: #333;
  --text-light: #666;
  --background: #f5f5f5;
  --card-bg: #fff;
  --border: #e0e0e0;
  --success: #4caf50;
  --danger: #f44336;
  --warning: #ff9800;
  --locked: #888;
}

body {
  background-color: var(--background);
  color: var(--text);
  line-height: 1.6;
}

button {
  cursor: pointer;
  border: none;
  border-radius: 4px;
  padding: 8px 16px;
  font-weight: 500;
  transition: all 0.2s ease;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* App Container */
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Header Styles */
.app-header {
  background: linear-gradient(90deg, var(--primary-dark), var(--primary));
  color: white;
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  letter-spacing: 1px;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

.nav-menu {
  display: flex;
  gap: 1rem;
}

.nav-menu button {
  background: transparent;
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 0.5rem 1rem;
  border-radius: 4px;
}

.nav-menu button:hover {
  background: rgba(255, 255, 255, 0.1);
}

.user-section {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.username {
  font-weight: 500;
}

.profile-pic img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid white;
}

.logout-btn {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  padding: 0.5rem 1rem;
}

.logout-btn:hover {
  background-color: rgba(255, 255, 255, 0.3);
}

/* Main Content */
.main-content {
  flex: 1;
  padding: 1rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

/* Login Styles */
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #3a7bd5, #3a6073);
  padding: 1rem;
}

.login-form-wrapper {
  background-color: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
}

.game-title {
  color: var(--primary);
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 0.5rem;
  text-shadow: 1px 1px 0px rgba(0, 0, 0, 0.1);
}

.game-tagline {
  color: var(--text-light);
  text-align: center;
  margin-bottom: 2rem;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.error-message {
  color: var(--danger);
  background-color: rgba(244, 67, 54, 0.1);
  padding: 0.75rem;
  border-radius: 4px;
  font-size: 0.9rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 500;
  color: var(--text);
}

.form-group input {
  padding: 0.75rem;
  border: 1px solid var(--border);
  border-radius: 4px;
  font-size: 1rem;
}

.form-group input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 2px rgba(58, 123, 213, 0.2);
}

.login-button {
  background-color: var(--primary);
  color: white;
  padding: 0.75rem;
  font-size: 1rem;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.login-button:hover {
  background-color: var(--primary-dark);
}

.login-options {
  display: flex;
  justify-content: center;
}

.guest-button {
  background-color: transparent;
  color: var(--primary);
  border: 1px solid var(--primary);
  width: 100%;
  padding: 0.75rem;
}

.guest-button:hover {
  background-color: rgba(58, 123, 213, 0.1);
}

/* Game Feed Styles */
.game-feed {
  background-color: var(--card-bg);
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 1.5rem;
}

.game-feed h2 {
  margin-bottom: 1.5rem;
  color: var(--primary-dark);
}

.match-filter {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  overflow-x: auto;
  padding-bottom: 0.5rem;
}

.filter-btn {
  background-color: transparent;
  border: 1px solid var(--border);
  color: var(--text-light);
  white-space: nowrap;
}

.filter-btn.active {
  background-color: var(--primary);
  color: white;
  border-color: var(--primary);
}

.match-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1rem;
}

.match-card {
  background-color: white;
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: transform 0.2s, box-shadow 0.2s;
}

.match-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.match-type {
  font-weight: bold;
  color: var(--primary-dark);
  font-size: 1.1rem;
}

.match-details {
  display: flex;
  justify-content: space-between;
  color: var(--text-light);
  font-size: 0.9rem;
}

.match-status {
  font-weight: 500;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  width: fit-content;
  font-size: 0.9rem;
}

.match-status.open {
  background-color: rgba(76, 175, 80, 0.1);
  color: var(--success);
}

.match-status.in-progress {
  background-color: rgba(255, 152, 0, 0.1);
  color: var(--warning);
}

.join-btn {
  background-color: var(--primary);
  color: white;
  width: 100%;
  padding: 0.5rem;
  margin-top: 0.5rem;
}

.join-btn:hover:not(:disabled) {
  background-color: var(--primary-dark);
}

.join-btn:disabled {
  background-color: var(--border);
  color: var(--text-light);
}

/* Profile Styles */
.profile-container {
  background-color: var(--card-bg);
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 1.5rem;
}

.profile-header {
  display: flex;
  align-items: center;
  gap: 2rem;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--border);
}

.profile-avatar img {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 3px solid var(--primary);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.profile-info h2 {
  margin-bottom: 1rem;
  color: var(--primary-dark);
}

.profile-stats-summary {
  display: flex;
  gap: 1.5rem;
}

.profile-stats-summary .stat {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-label {
  font-size: 0.9rem;
  color: var(--text-light);
}

.stat-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--primary);
}

.profile-tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  border-bottom: 1px solid var(--border);
  padding-bottom: 0.5rem;
}

.tab-button {
  background-color: transparent;
  border: none;
  padding: 0.75rem 1.5rem;
  font-weight: 500;
  color: var(--text-light);
  transition: all 0.2s ease;
  border-bottom: 2px solid transparent;
}

.tab-button.active {
  color: var(--primary);
  border-bottom: 2px solid var(--primary);
}

.profile-content {
  padding: 1rem 0;
}

.stats-panel h3,
.achievements-panel h3,
.loadout-panel h3 {
  margin-bottom: 1.5rem;
  color: var(--primary-dark);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 1rem;
}

.stat-card {
  background-color: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
}

.stat-card-value {
  font-size: 2rem;
  font-weight: bold;
  color: var(--primary);
  margin-bottom: 0.5rem;
}

.stat-card-label {
  font-size: 0.9rem;
  color: var(--text-light);
}

.achievements-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.achievement-card {
  display: flex;
  align-items: center;
  padding: 1rem;
  background-color: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  transition: transform 0.2s;
}

.achievement-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.achievement-card.completed {
  border-left: 4px solid var(--success);
}

.achievement-card.locked {
  opacity: 0.7;
  border-left: 4px solid var(--locked);
}

.achievement-icon {
  font-size: 2rem;
  margin-right: 1rem;
  min-width: 40px;
  text-align: center;
}

.achievement-details {
  flex: 1;
}

.achievement-name {
  font-weight: bold;
  margin-bottom: 0.25rem;
}

.achievement-description {
  font-size: 0.9rem;
  color: var(--text-light);
}

.achievement-status {
  font-size: 1.2rem;
  margin-left: 1rem;
}

.character-selection,
.weapon-selection {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.character-card,
.weapon-card {
  background-color: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  transition: transform 0.2s;
}

.character-card:hover,
.weapon-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.character-card.locked,
.weapon-card.locked {
  opacity: 0.7;
}

.character-image {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background-color: var(--primary);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  margin-bottom: 1rem;
  align-self: center;
}

.character-name,
.weapon-name {
  font-weight: bold;
  margin-bottom: 0.5rem;
  color: var(--primary-dark);
}

.character-stats,
.weapon-stats {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  margin-bottom: 1rem;
}

.character-stat,
.weapon-stat {
  font-size: 0.9rem;
  color: var(--text-light);
}

.character-select-btn,
.weapon-select-btn {
  background-color: var(--primary);
  color: white;
  padding: 0.5rem;
  margin-top: auto;
}

.character-select-btn:hover:not(:disabled),
.weapon-select-btn:hover:not(:disabled) {
  background-color: var(--primary-dark);
}

/* Media Queries */
@media (max-width: 768px) {
  .app-header {
    flex-direction: column;
    gap: 1rem;
    padding: 1rem 0.5rem;
  }
  
  .user-section {
    width: 100%;
    justify-content: space-between;
  }
  
  .nav-menu {
    width: 100%;
    justify-content: center;
  }
  
  .match-list {
    grid-template-columns: 1fr;
  }
  
  .profile-header {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .character-selection,
  .weapon-selection {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .profile-tabs {
    overflow-x: auto;
    padding-bottom: 0.5rem;
  }
  
  .tab-button {
    white-space: nowrap;
    padding: 0.5rem 1rem;
  }
  
  .login-form-wrapper {
    padding: 1.5rem;
  }
}
`;

document.head.appendChild(styleElement);

// Mount the React application
ReactDOM.createRoot(document.getElementById('renderDiv')).render(<App />);
>>>>>>> updated
]]>
</rosieEdit>
</rosieArtifact>