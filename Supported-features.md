- Normal notification
    ```sh
    notify-send 'Hello' 'World!'
    ```
    ![hello-world](https://github.com/ultrabig/WslNotifyd/assets/161245554/6363a0f1-368b-4f8f-bf9d-2bba14324ec5)
- Wait dismiss/action
    ```sh
    notify-send -w foo
    ```
- Actions
    ```sh
    notify-send -A 'action1=aaa' foo
    # with icons
    notify-send -h 'boolean:action-icons:true' -A 'firefox=Firefox' foo
    ```
    ![action1](https://github.com/ultrabig/WslNotifyd/assets/161245554/91e81e2d-156c-4c93-af62-69dc19087240)
    ![action-icons](https://github.com/ultrabig/WslNotifyd/assets/161245554/3843b5d0-b1d4-4933-b825-077fe639289c)
- Urgency (critical only)
    ```sh
    notify-send -u critical foo
    ```
    ![critical](https://github.com/ultrabig/WslNotifyd/assets/161245554/6956ca82-aa44-4ffe-a404-3ac45918bf30)
- Custom icons
    ```sh
    notify-send -i firefox foo
    ```
    ![custom-icon](https://github.com/ultrabig/WslNotifyd/assets/161245554/04628753-d1a3-40de-a1a4-4796a3eab2b7)
- Custom images
    ```sh
    # 1*1 blue pixel (width, height, rowstride, has_alpha, bits_per_sample, channels, rgb data array)
    notify-send -h 'variant:image-data:(int32 1, int32 1, int32 3, false, int32 8, int32 3, [byte 0, 0, 255])' foo
    # specify custom image path
    notify-send -h 'string:image-path:/path/to/image.png' foo
    ```
    ![image-data](https://github.com/ultrabig/WslNotifyd/assets/161245554/4328918f-12a1-4e9a-8da9-8647a1f867a0)
    ![image-path](https://github.com/ultrabig/WslNotifyd/assets/161245554/2d1bf95e-e21a-4e26-9abe-66bfcf499819)
- Custom sounds
    - You need to choose from the [predefined sounds](https://learn.microsoft.com/en-us/uwp/schemas/tiles/toastschema/element-audio) for the `sound-name`
    ```sh
    notify-send -h 'string:sound-name:ms-winsoundevent:Notification.Reminder' foo
    ```
- Suppress sounds
    ```sh
    notify-send -h 'boolean:suppress-sound:true' foo
    ```
- Replace existing notifications
    ```sh
    $ notify-send -p foo
    1
    $ notify-send -r 1 bar
    ```
- Add an inline reply textbox (non-standard KDE feature)
    ```sh
    notify-send -h 'string:x-kde-reply-placeholder-text:AAA' -A inline-reply='Reply' foo
    ```
    ![inline-reply](https://github.com/ultrabig/WslNotifyd/assets/161245554/a803edd2-2562-4ec7-877e-3965a52ee4c4)

    Use the following script to monitor replies.
    ```sh
    busctl --user \
        --match="type='signal',
            interface='org.freedesktop.Notifications',
            path='/org/freedesktop/Notifications',
            member='NotificationReplied'" \
        monitor
    ```