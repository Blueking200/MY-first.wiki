<rosieArtifact title="Basic App Structure">
<rosieEdit file="main.js">
<![CDATA[
<<<<<<< HEAD
// Empty Code
=======
import React from 'react';
import ReactDOM from 'react-dom';
import { App } from 'App';

// Mount the React application
ReactDOM.createRoot(document.getElementById('renderDiv')).render(<App />);
>>>>>>> updated
]]>
</rosieEdit>

<rosieCreate file="App.js">
<![CDATA[
import React, { useState } from 'react';
import { Header } from 'Header';
import { Feed } from 'Feed';
import { Login } from 'Login';
import { Profile } from 'Profile';

export function App() {
  const [currentUser, setCurrentUser] = useState(null);
  const [currentPage, setCurrentPage] = useState('login');
  
  const handleLogin = (user) => {
    setCurrentUser(user);
    setCurrentPage('feed');
  };
  
  const handleLogout = () => {
    setCurrentUser(null);
    setCurrentPage('login');
  };
  
  const handleNavigate = (page) => {
    setCurrentPage(page);
  };
  
  return (
    <div className="app-container">
      {currentUser && (
        <Header 
          user={currentUser} 
          onLogout={handleLogout} 
          onNavigate={handleNavigate} 
        />
      )}
      
      <main className="main-content">
        {currentPage === 'login' && <Login onLogin={handleLogin} />}
        {currentPage === 'feed' && <Feed user={currentUser} />}
        {currentPage === 'profile' && <Profile user={currentUser} />}
      </main>
    </div>
  );
}
]]>
</rosieCreate>
</rosieArtifact>