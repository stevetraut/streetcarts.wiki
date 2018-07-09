You can experiment with the StreetCarts API by deploying its proxies to Edge and setting up an API BaaS application for its data. Once it's set up, you can use a client to try out the API.

> Before beginning  the steps here, you should have created an Edge organization and environment, as well as an API BaaS organization and application. See the [Getting Started](https://github.com/apigee/streetcarts/wiki/Getting-Started) page for more information.

  
1. **[Build and deploy the proxies](##build-and-deploy-the-proxies)**.

   Use the steps below to deploy StreetCarts to your Edge organization with Maven.

2. **[Add user groups and roles](#add-user-groups-roles-and-permissions-to-the-data-store)**. 

   Once you've got the proxies deployed, you'll make a few configuration settings to your API BaaS app.

3. **[Add data](#add-data-to-streetcarts)**.

   Add a few users and some food cart data you can play with.

4. **[Make calls to StreetCarts](#make-calls-to-streetcarts)**.

   Use the HTTP client of your choice to call the StreetCarts API.

# Build and deploy the proxies

Use scripts in the repository to deploy StreetCarts to your Edge organization with Maven. 

> This setup is based on the Apigee Maven plugin: https://github.com/apigee/apigee-deploy-maven-plugin.

To deploy StreetCarts, follow these steps:

1. [Download and install software](#download) for Java, Maven, git, and Node.js.

2. [Run the build script](#runscript).

## Download and install software

1. Make sure you have Java 1.7 or later. 

   Type `java -version` in the terminal to find out your version. [Upgrade to the latest version of Java](https://java.com/) if needed.
2. [Download and install Maven 3.x](http://maven.apache.org/download.cgi).
   
   Then add Maven to your ~/.bash\_profile so that the `mvn` command is recognized. For example, in `~/.bash_profile`, add: 
   
   ```bash
   export PATH=/Users/me/development/apache-maven-3.3.3/bin:$PATH
   ```

   pointing to wherever you've stashed Maven.

3. Make sure you have the `git` command-line tool installed. 

   In a terminal window, run `which git` or `git --version`. If you don't have it, [install it](https://git-scm.com/).

4. Make sure you have the latest Node.js installed.

   In a terminal window, run `which node` or `node -v` to see if you already have it. If you don't have it, [install it](https://nodejs.org/en/download/).

## Run the build script

1. cd to **streetcarts/proxies/src/gateway/bin**

2. Run the shell script: ```./main.sh```

   The script should pull the latest from the repository and install (on your Edge server) Node.js plugins required by the data-manager proxy. 

   You will be prompted to enter your Edge email, password, org name, and deployment environment. The deployment environment is typically either the Edge Cloud, https://api.enterprise.apigee.com. 

   <!-- If you want to pass options on the command line:

   ```bash
   ./main.sh  -u sfoo@apigee.com -p PWORD -o myorg -e https://api.enterprise.apigee.com
   ```

   Use the -h option for help:

   ```bash
   ./main.sh  -h
   ``` -->

3. In the Edge UI, check your org to make sure the following were created and deployed:
   * The following API proxies: `data-manager`, `accesstoken`, `users`, `foodcarts`, `menus`, `items`, `reviews`. In Develop view, the data-manager should also have `node-modules-*` resources in the Scripts pane.
   * An environment-scoped KVM: In APIs > Environment Configuration > Key Value Maps, you should see a `DATA-MANAGER-API-KEY` map containing a `X-DATA-MANAGER-KEY` key and value.
   * One developer: `StreetCarts Developer`.
   * Three apps: `SC-DATA-MANAGER-APP`, `SC-APP-UNLIMITED`, `SC-APP-TRIAL`.
   * Three API products, each with an associated app: `SC-DATA-MANAGER-PRODUCT`, `SC-PRODUCT-UNLIMITED`, `SC-PRODUCT-TRIAL`.

If you don't see any or all of these resources, try running the script again and look for fundamental errors, such as command-line commands that aren't recognized, which means you need to double-check your installations of Maven, Java, and git. You can also see [Troubleshooting](https://github.com/apigee/streetcarts/wiki/Troubleshooting) for tips.

# Add user groups, roles, and permissions to the data store

Before running StreetCarts, you'll need to make a few general permissions settings in API BaaS. These changes will set data store permissions so that you can add new data with the API.

If you've previously created these groups, roles, and permissions, this script will delete and re-create them.

> Note: This is an alternative to the [manual process](https://github.com/apigee/streetcarts/wiki/Troubleshooting#user-content-manually-configuring-api-baas-in-the-admin-console) using the API BaaS admin console.

Add user groups, roles, and permissions by running the following command in the `seed` directory. 

1. cd to `streetcarts/proxies/src/gateway/bin/seed`.
2. Run the following (be sure to use the name of your streetcarts-config.json file if it's different):

   `node streetcarts-config-seed configure-baas ./streetcarts-config.json`

  > If you get any `cannot find module <module_name>` errors, install those by running `npm install <module_name>`.

You can confirm that the changes were made by going to the API BaaS admin console for your organization and application, then looking in the Users section for **Foodcart Owners** groups and roles. See the [troubleshooting page](https://github.com/apigee/streetcarts/wiki/Troubleshooting#user-content-manually-configuring-api-baas-in-the-admin-console) for information on how permissions should be set up.

# Add data to StreetCarts

After you've configured Edge and API BaaS as described above, you can try out the API you've set up by adding data. You can do this in one of the following ways: 

* **[Seed the data store with a script](#seed)**.

   The script uses the StreetCarts API to add user, food carts, menus, and items.
* **[Add data one call at a time](#curl)** using a client such as cURL.

   You can use a client to register a user, authenticate as that user, then start adding food carts, menus, and items.

## Seeding the data store with a batch script

You can use the included Node.js scripts to add several food carts, food items, and menus to the data store in a batch. The script uses the StreetCarts API to add the data.

> The data in `combined-seed-data.json` includes all the foodcart, menu, and item data for convenience (associating menus and items with the correct foodcart). To import data one cart or menu or item at a time, copy data from the JSON seed files named for the type of entity they contain (such as items.json).

1. In a console window, cd to `/streetcarts/proxies/src/gateway/bin/seed`.

2. **Add user data** by running the following with the users.json file in the `data` directory.

   `node streetcarts-config-seed register-users ./data/users.json`


3. **Add foodcart data** by running the following with the combined-seed-data.json and users.json files in the `data` directory. 

   You're including user.json here so that the script can authenticate as each user, then POST the food cart data as that user.

   (Right-scroll to see the full command.)
   ```
   node streetcarts-config-seed create-foodcarts ./data/combined-seed-data.json ./data/users.json
   ```

Now that you've got data in the app, test it! Use a client to [make a call to the StreetCarts API](#calls).

## Adding data one API call at a time

As an alternative to seeding data with the previous batch script, you can add data by making one API call at a time, as a client app might. The order of these calls is generally like this:

1. POST to /users to register a user.
2. POST to /accesstoken to authenticate as the new user. POSTing food cart, menus, and items requires that you have authenticated and have an access token. 
3. POST with your access token to /foodcarts to create a food cart and retrieve its cart UUID.
4. POST with your access token to /foodcarts/{cartUUID}/item or /foodcarts/{cartUUID}/menu to create an item or a menu.

> The following uses the sample data included at `/streetcarts/proxies/src/gateway/bin/seed/data`.
> 

**Example:**

1. In the `data` directory, open users.json and copy out the first stanza of user data, such as this:

   ```json
   {
       "firstName": "Liz",
       "lastName": "Lynch",
       "address": "Ap #614-3294 Arcu Street",
       "city": "Grand Island",
       "region": "NE",
       "postalCode": "69010",
       "email": "lizzie@example.com",
       "username": "Liz456",
       "password": "Password1"
   }
   ```

2. Using cURL, POST the user data JSON to the `/streetcarts/users` endpoint to add the data about this user. Keep in mind the following:
   * Include an `x-api-key` header with the consumer key value from either of your StreetCarts developer apps. (To get this, in the management console, click Publish > Developer Apps, then click either SC-APP-UNLIMITED or SC-APP-TRIAL to see the consumer key.)
   * The username, email, and password are required in the JSON.

   For example, you might have the following:
 
   ```
   curl -H "Content-Type: application/json" -H "x-api-key: n7reKkaYWiMVQopc2AG1jGB8yywGk8gV" -X POST -d '{"firstName": "Liz","lastName": "Lynch","address": "Ap #614-3294 Arcu Street","city": "Grand Island","region": "NE","postalCode": "69010","email": "lizzie@example.com","username": "Liz456","password": "Password1"}' https://myorg-myenv.apigee.net/v1/streetcarts/users
   ```
   The response from a successful post should be JSON representing the user entity that was created in the data store. You can also check for the user in the API BaaS admin console.
3. Get the Base64 value of your developer app's consumer key and secret.

   You'll need this when authenticating as the user you just created. You'll create a food cart as that user.
 
   Get the consumer key and secret from the Edge developer app details page, then paste them (separated by a colon) into the form at [Base64](https://www.base64encode.org/enc/curl/).
 
   For example, `n7reKkaYWiMVQopc2AG1jGB8yywGk8gV:wU3fimXrjQU8RfU3` encodes to `bjdyZUtrYVlXaU1WUW9wYzJBRzFqR0I4eXl3R2s4Z1Y6d1UzZmltWHJqUVU4UmZVMw==`

4. Using cURL, authenticate with StreetCarts by POSTing the username and password from the user you created to the `/streetcarts/accesstoken` endpoint. 

   The request should include:
   * A consumer key value as an `x-api-key` header, as when you posted the user data.
   * The Base64-encoded consumer key and secret as an `Authorization:Basic` header.
   * The username and password as the POST body.
 
   Here's an example:

   ```
   curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "x-api-key: n7reKkaYWiMVQopc2AG1jGB8yywGk8gV" -H "Authorization:Basic bjdyZUtrYVlXaU1WUW9wYzJBRzFqR0I4eXl3R2s4Z1Y6d1UzZmltWHJqUVU4UmZVMw==" -X POST -d "grant_type=password&username=Liz456&password=Password1" https://myorg-myenv.apigee.net/v1/streetcarts/accesstoken
   ```
   The successful authentication request will return JSON representing the OAuth token, with an `access_token` property.
 
5. From the JSON returned by the API call, copy the `access_token` value.

6. In the `streetcarts/proxies/src/gateway/bin/seed/data` directory, open foodcarts.json and copy out the first stanza of foodcart data, such as this:

   ```
   {
       "cartName": "The Grilled Cheese Grill",
       "url": "http://grilledcheesegrill.com/",
       "location": {
           "address": "1027 NE Alberta St",
           "city": " Portland",
           "region": "OR",
           "country": "US",
           "postalCode": "97211",    
           "latitude": 45.559216,
           "longitude": -122.654941,
           "shortAddress": "NE 11th and Alberta"
       },
       "phone": "503 206 8959",
       "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras vitae lorem placerat, vehicula urna eu, commodo turpis.",
       "hours": "Tues-Thurs: 11:30-9; Friday, Saturday: 11:30-late; Sunday: 11:30-8; closed Mondays"
   }
   ```

7. Use cURL to POST to the `/streetcarts/foodcarts` endpoint, passing the `access_token` value in an `Authorization:Bearer` header. Here's an example:

   ```
   curl -i -H "Content-Type: application/json" -H "Authorization:Bearer q2DU2VNN54Lgy0WxXr5IlLYld6cn" -X POST -d '{"cartName": "The Grilled Cheese Grill","url": "http://grilledcheesegrill.com/","location": {"address": "1027 NE Alberta St","city": " Portland","region": "OR","country": "US","postalCode": "97211","latitude": 45.559216,"longitude": -122.654941,"shortAddress": "NE 11th and Alberta"},"phone": "503 206 8959","description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.","hours": "Tues-Thurs: 11:30-9; Friday, Saturday: 11:30-late; Sunday: 11:30-8; closed Mondays"}' https://myorg-myenv.apigee.net/v1/streetcarts/foodcarts
   ```

   The post's response will be JSON representing the food cart data as it is in the data store, including the UUID to identify it.
 
8. Test the POST with a GET to retrieve the food cart data, including the cart's UUID after `foodcarts/`, as in this example:

   ```
   curl -i -H "x-api-key: n7reKkaYWiMVQopc2AG1jGB8yywGk8gV" -H "Authorization:Bearer q2DU2VNN54Lgy0WxXr5IlLYld6cn" https://myorg-myenv.apigee.net/v1/streetcarts/foodcarts/6dc152ea-df1d-11e5-8360-275a9243b227
   ```
 
With additional requests, you can post menu items and create menus. Remember that each POST has to be made as a registered user -- in other words, with a user's OAuth token as the value for an `Authorization:Bearer` header

Here's a suggested sequence:

* Add a menu item (from items.json) to the food cart you created:

   ```
   POST https://myorg-myenv.apigee.net/v1/streetcarts/foodcarts/{cartUUID}/items -d {item-json}
   ```
* Add a menu (from menus.json) to the food cart you created:
   ```
   POST https://myorg-myenv.apigee.net/v1/streetcarts/foodcarts/{cartUUID}/menus -d {menu-json}
   ```
* Add the item you created to the menu you created:
   ```
   PUT https://myorg-myenv.apigee.net/v1/streetcarts/menus/{menuUUID}/items/{itemUUID}
   ```

# Make calls to StreetCarts

Once you've set up StreetCarts, you can use a client to try out its APIs. 

## Quick cURL test

In the Edge management console, grab the consumer key from StreetCarts' SC-APP-TRIAL or SC-APP-UNLIMITED developer app. Use the consumer key as an API key when making a call that *doesn't* require an OAuth token, such as this GET call:

```
curl https://<your_org>-test.apigee.net/v1/streetcarts/foodcarts -H 'x-api-key: <your api key>'
```

## Postman

You can use [included collection and environment files](https://github.com/apigee/streetcarts/tree/master/streetcarts/clients/postman) for the [Postman application](https://www.getpostman.com/) to call StreetCarts APIs.