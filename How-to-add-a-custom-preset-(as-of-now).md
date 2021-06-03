Currently to add a preset you have to modify the code. Here is an example:
```js
app.get('/customurl', (req, res) => {
        assets.large_image = 'large image';
        //assets.small_image = 'small image';
        assets.large_text = 'Large icon hover text';
        assets.small_text = 'Small icon hover text';
        /*activity.buttons = [
            {
              "label": "Button 1",
              "url": "https://button1"
            },
            {
              "label": "Button 2",
              "url": "https://button2"
            }
          ];*/
        activity.assets = assets;
            console.log('Presence Sent')
            client.login({ clientId: 'discord client id' })

        console.log()
        var obj = JSON.stringify(data)

    } catch (err) {
        console.error(err);
    }
}
    console.log('status set')
    res.sendStatus(200);
});
```