## Usage

#### Import modules
```javascript
import { MAS, MASUser } from 'react-native-ca-mas';

```

#### MAS.debug()
```javascript
MAS.debug()
```

#### MAS.getState()
```javascript
MAS.getState()
.then((t) => console.log('state:', t))
.catch((e) => console.log('state error:', e))
```

#### MAS.isAuthenticationListenerRegistered()
```javascript
MAS.isAuthenticationListenerRegistered()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MAS.invoke(path: string, [options: object])
```javascript
MAS.invoke('/foo', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
  },
  body: {
    foo: 123,
  }
})
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.getCurrentUser()
```javascript
MASUser.getCurrentUser()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.getAuthCredentialsType()
```javascript
MASUser.getAuthCredentialsType()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.login(username: string, password: string)
```javascript
MASUser.login('mark', 'dadada')
.then(res => console.log(res))
.catch(error => console.log(error))
```
