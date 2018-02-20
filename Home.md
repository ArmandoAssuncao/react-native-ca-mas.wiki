## Usage

#### Import modules
```javascript
import { MAS, MASdevice, MASUser } from 'react-native-ca-mas';

```

#### MAS.debug(): void
```javascript
MAS.debug()
```

#### MAS.getState(): Promise
```javascript
MAS.getState()
.then((t) => console.log('state:', t))
.catch((e) => console.log('state error:', e))
```

#### MAS.isAuthenticationListenerRegistered(): Promise
```javascript
MAS.isAuthenticationListenerRegistered()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MAS.invoke(path: string[, options: object]): Promise
```javascript
MAS.invoke(path: string, {
  method: string, // default: 'GET'
  headers: object, // default: null
  body: object, // default: null
})
```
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

#### MASDevice.deregister(): Promise\<void\>
```javascript
MASUser.deregister()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.getIdentifier(): Promise\<string\>
```javascript
MASUser.getIdentifier()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.isRegistered(): Promise\<boolean\>
```javascript
MASUser.isRegistered()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.resetLocally(): void
```javascript
MASUser.resetLocally()
```

#### MASUser.getAuthCredentialsType(): Promise
```javascript
MASUser.getAuthCredentialsType()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.login(username: string, password: string): Promise
```javascript
MASUser.login('mark', 'dadada')
.then(res => console.log(res))
.catch(error => console.log(error))
```
