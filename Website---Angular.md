# Website - Angular

Laatste versie van de website op branch development-WEBSITE beschikbaar op

[https://hunted-website.web.app/](https://hunted-website.web.app/)

## Route toevoegen en authorizen

### In app-routing.module.ts

```
const routes: Routes = [  
  { path : 'setup', component: SetupComponent, canActivate: [AuthGuard] },  
  { path : 'game', component: GameComponent, canActivate: [AuthGuard] },  
  { path : 'login', component: LoginComponent },  
  { path: '',   redirectTo: '/login', pathMatch: 'full' }  
];
```

Route toevoegen, verwijzen naar component, en `canActivate: [AuthGuard]` attribuut toevoegen op routes waar de admin ingelogd voor moet zijn.'

## Gebruik maken van de JWT token.

### JWT token gebruiken in requests

De JWT token wordt bij inloggen opgeslagen in localStorage. De `AuthInterceptor` in `helpers/authconfig.interceptor.ts` voegt de token automatisch toe als Bearertoken op elke `HttpRequest`. Nieuwe en bestaande services kunnen dus calls maken worden zonder handmatig de JWT token toe te voegen.

### JWT token ophalen

Om de JWT token op te halen wordt de `AuthService` uit `services/auth` gebruikt, voeg deze toe in de constructor van je component. Om te kijken of de token bestaat/de gebruiker ingelogd is, kan de methode `authService.isLoggedIn()` gebruikt worden.

Om de token op te halen, wordt `authService.getToken()` gebruikt.

### Een service gebruiken in een component

Om een service te injecten in een component wordt deze geïmporteerd in het component en geïnjecteerd in de constructor.

```
import { AuthService } from '../../services/auth/auth.service';

constructor(public authService: AuthService) {

}

```