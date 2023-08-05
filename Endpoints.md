# 💻 Endpoints

***
This will list every AppLink endpoint.
[References](https://github.com/SelyanSel/AppLink/blob/main/.applink/server/main.js)<br><br>
_LIST NOT FINISHED! FOR FULL ENDPOINTS, CHECK OUT THE CODE [HERE](https://github.com/SelyanSel/AppLink/blob/main/.applink/server/main.js)_
***

* /api/openApp [View in source](https://github.com/SelyanSel/AppLink/blob/dda819caa65391b9e191e07e1eb09b7e5d3c6eb4/.applink/server/main.js#L87-L138)<br>
_description_ -> Opens a application on the computer, specified by it's name. Must be referenced in [the appsRegistery.json](https://github.com/SelyanSel/AppLink/blob/main/.applink/server/apps/appsRegistery.json).<br>
_params_ -> name == the name of the app (referenced in [the appsRegistery.json](https://github.com/SelyanSel/AppLink/blob/main/.applink/server/apps/appsRegistery.json) | pass == the password (=accessPassword , see .env)<br><br>
_return_ | Success: {status:"ok"}<br>
_return_ | Unknown app: {status:"Unknown command or app."}<br>
_return_ | Failure: {status:"Unauthorized."}<br>

***

* /api/stopServer [View in source](https://github.com/SelyanSel/AppLink/blob/df616ada84d74b021339af4eae3c38a624dddb59/.applink/server/main.js#L222-L233)<br>
_description_ -> Stops the server.<br>
_params_ -> pass (=accessPassword , see .env)<br><br>
_return_ | Success: {status:"Server stopped."}<br>
_return_ | Failure: {status:"Unauthorized."}<br>

***

* /api/ping [View in source](https://github.com/SelyanSel/AppLink/blob/df616ada84d74b021339af4eae3c38a624dddb59/.applink/server/main.js#L235-L237)<br>
_description_ -> Pings the server.<br><br>
_return_ | Success: "Pong!"<br>

***

* /api/isUsingPassword [View in source](https://github.com/SelyanSel/AppLink/blob/df616ada84d74b021339af4eae3c38a624dddb59/.applink/server/main.js#L239-L241)<br>
_description_ -> Returns if the server requires password for any action.<br><br>
_return_ | Success: "true"/"false"

***

* /api/getApps [View in source](https://github.com/SelyanSel/AppLink/blob/df616ada84d74b021339af4eae3c38a624dddb59/.applink/server/main.js#L243-L259)<br>
_description_ -> Gets the available apps in a JSON format. If server requires password, you need to specify the "pass" parameter.<br>
_params_ -> pass (=accessPassword , see .env)<br><br>
_return_ | Success: {apps in json format}<br>
_return_ | Failure: {status:"Unauthorized."}<br>

***

More getting referenced soon.