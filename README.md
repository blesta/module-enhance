# Enhance

Enhance is a next-gen shared hosting control panel.

## Install the Module

1. You can install the module via composer:

    ```
    composer require blesta/enhance
    ```

2. OR upload the source code to a /components/modules/enhance/ directory within
your Blesta installation path.

    For example:

    ```
    /var/www/html/blesta/components/modules/enhance/
    ```

3. Log in to your admin Blesta account and navigate to
> Settings > Modules

4. Find the Enhance module and click the "Install" button to install it

5. You're done!

## Place websites in a server group

Enhance can place new websites on the servers of a server group, for example one group per region.

- **Per package:** edit the package and choose a Server Group. Leave it on Automatic to let Enhance choose the server.
- **Chosen by the customer:** create a configurable option named `enhance_server_group` (type Drop-down, client can add) and give each value the name of an Enhance server group, such as Europe, as the value. A group ID works too. The option overrides the package setting, and an order whose value matches no group is refused.

Enhance accepts a server group only when the website's plan allows it. In Enhance, edit the plan (Settings > Packages), choose the groups under Server group placement and tick "Allow customer to select server group placement while adding a site". A group outside the plan is refused by Enhance and the order fails.
