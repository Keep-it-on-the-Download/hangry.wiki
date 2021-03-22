# PWA Features

#### Currently Implemented
* Geolocation
```javascript
navigator.geolocation.getCurrentPosition((position) => { ... })
```

* Contact Picking
```javascript
const props = ['name', 'email', 'tel', 'address', 'icon'];
const opts = { multiple: true };
const supported = 'contacts' in navigator && 'ContactsManager' in window;

if (supported) {
    const contacts = await navigator.contacts.select(props, opts);
    console.table(contacts);
}
```

#### Planned Implementation
* Custom Installation
* App Shortcuts
* Idle Detection