# Service Worker doesn't work with POST method
- Service worker does cache POST responses because of some reason.
- We are going to store and read POST responses in localStorage.

# Adding offline feature to POST method
- change your function like blow example:
```js
componentDidMount() {
    if (navigator.onLine) {  // navigator tell browser weather you are online or offline
      if (firebase.auth().currentUser !== undefined) {

            // Do your normal fetch here

            }).then(res => res.json())
              .then((data) => {

                // Save incoming data using localStorage.setItem. KEY AND VALUE CAN BE STRING ONLY.
                // KEY AND VALUE MUST HAVE UNIQUE NAME. className-attributeName is recommended. 
                localStorage.setItem('DashboardRouter-teacher', (data.userData.type === 'teacher').toString());
                localStorage.setItem('DashboardRouter-userData', JSON.stringify(data.userData));

                this.setState({
                  teacher: data.userData.type === 'teacher',
                  userData: data.userData ? data.userData : {},
                });
              })
              .catch((err) => {
                console.log(err);
              });
          });
      }
    } else { // This block is for offline mode.
      this.setState({
        teacher: localStorage.getItem('DashboardRouter-teacher') === 'true',
        userData: JSON.parse(localStorage.getItem('DashboardRouter-userData')),
      });
    }
  }
```

# Testing
- Service worker does not work in localhost neither via HTTP.
- Only support chrome Version 70.0.3538.110 (Official Build) (64-bit).
- If you want to test, you can create a new firebase,  copy our datebase to it, and deploy website to the new firebase.
- OR YOU CAN DEPLOY TO CURRENT FIREBASE USING `firebase deploy`. You will need to install workbox by `npm install workbox-cli --global`
- Press F12 to see your data in local storage or swipe to offline mode.

# What else?
- Nothing else you have to change.