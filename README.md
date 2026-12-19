
<div class="login-box">
  <h2>Integration System</h2>
  <h3>Login Account</h3>

  <input
    type="text"
    placeholder="Username"
    [(ngModel)]="username">

  <input
    type="password"
    placeholder="Password"
    [(ngModel)]="password">

  <button (click)="login()">SIGN IN</button>
</div>
