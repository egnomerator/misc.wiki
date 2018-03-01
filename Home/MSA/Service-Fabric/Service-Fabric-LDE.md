# Service Fabric LDE

## Configure Local Cluster Fileshare

source: [SO post](https://stackoverflow.com/a/46294380)

### Preliminary Steps (if a cluster has already been setup)

- Stop the cluster
- Remove the cluster
- Delete `SfDevCluster` folder from `C:`
    - Assuming that `%systemdrive%` is the `C:` drive

### Main Steps

- Update the JSON manifest files (details below)
- Reset the cluster (if applicable)

### Updating the JSON manifest files

Where
- Navigate to `C:\Program Files\Microsoft SDKs\Service Fabric\ClusterSetup`
    - Assuming that `%systemdrive%` is the `C:` drive
- Within this `ClusterSetup` directory, update the 4 manifest files
    - Update each of the `ClusterManifestTemplate.json` files in these folders
        - `NonSecure/FiveNode` 
        - `NonSecure/OneNode` 
        - `Secure/FiveNode` 
        - `Secure/OneNode` 

What to update in these manifest files
- Update the fileshare of the following path values
    - `diagnosticsStore.connectionstring`
    - `FabricDataRoot`
    - `FabricLogRoot`

note: the fileshares in these path values may be "`%systemdrive%`" or the actual drive letter
