Currently the only way for creating an Asset in the Web Ui is using the Wire Composer. The only Asset implementation that is possible to create in this way is the WireAsset.

Issue [#1420](https://github.com/eclipse/kura/issues/1420) proposes to introduce a dedicated section in the Web Ui focused on managing Assets and Drivers independently from the Wire Composer.

The requirements currently specify that the Assets created in the Wire Composer should be separate from those created in the new section of the Web Ui. (i.e. it is not possible to use an Asset created in the new section inside a Wire Graph).

It is also possible to allow sharing the instances created in the two section by performing these changes:

* WireAsset should no more extend Asset itself but use an existing (Base)Asset instance, the configuration of the new WireAsset will contain the pid of the desired Asset instance.
* In order to preserve backwards compatibility, some code that converts the existing WireAsset configurations to a (BaseAsset, attached WireAsset) pairs needs to be introduced.

### Driver and Asset section

#### Proposal 1

![proposal 1](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/drivers_and_assets_1.png)

In this proposal the new section will be divided in two parts:

* The left part contains a tree view that shows existing driver and asset instances, assets will be grouped by driver. The tree view also contains some elements that allow to create new asset and driver instances.

* The right part displays the configuration of the selected asset/driver, and contains a button that allows to delete the instance.

#### Proposal 2

![proposal 2](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/drivers_and_assets_2.png)

In this proposal the new section will be divided in three parts:

* The leftmost part contains a list of available driver instances along with a button that allows to create new driver instances

* The central part contains all the available asset instances attached to the driver instance selected from the leftmost list, along with a button that allows to create new asset instances

* The right part displays the configuration of the selected asset/driver, and contains a button that allows to delete the instance.

#### Proposal 3

![proposal 3](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/drivers_and_assets_3.png)

In this proposal the new section will be divided in two parts:

* The leftmost part contains a list of available driver instances along with a button that allows to create new driver instances

* The right part contains a tab-based view: the first tab allows to edit/remove the configuration of the driver selected on the left part, subsequent tabs allow to edit/remove the configuration of asset instances attached to the current driver, the last tab allows to create a new asset instance for the current driver

> Deleting a driver will cause all the attached assets to be deleted as well

### Wire composer

The usability of the Wire Composer can be improved to allow creating assets and drivers without switching to other sections of the WebUi.

#### Asset creation

![asset creation](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/asset_creation.png)

The dialog above is shown when the creation of a new asset is requested, it contains three fields:

* **Name**: the name of the new component
* **Driver**: the driver instance that needs to be used for the new component, the *New Driver* button allows to create a new driver instance on-the-fly, the configuration of the new instance can be edited without leaving the composer (see below).
* **Asset**: the asset instance that needs to be used for the new component. This field allows to pick from the list of assets attached to the driver instance selected above. The new Asset button allows to create a new asset on-the-fly.

> The **Asset** field will be available only considering the approach of having the asset instances shared between the Wire composer and the new section of the web ui.

#### Asset/Driver configuration

![wire_asset_config](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/wire_asset_config.png)

It will be possible to review and modify both the asset and the attached driver configuration directly from the Wire composer by clicking on an WireAsset component. The asset and driver configuration can be selected using a tab-based interface.

### Driver and asset creation dialogs

![dialogs](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/assets-drivers-ui-mockups/dialogs.png)
