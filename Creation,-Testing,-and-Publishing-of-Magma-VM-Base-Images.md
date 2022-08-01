The VMs used in Magma are handled with Vagrant. During usage, they are build on top of prebuild base images that are currently hosted in the Vagrant Cloud. This documentation describes how these base images can be created, tested, and published.

## 0. If you plan to upgrade to a new distribution version or different linux distribution

The magmacore artifactory must support this operating system / version!

As a first stept, prepare a manual test with the new OS version by changing the corresponding "`vm.box`" entry in `lte/gateway/Vagrantfile` to the generic target one (e.g. "`ubuntu/focal64`")  and adapt the box version to the one stated in the corresponding Vagrant Cloud account. Find the ansible playbook of the VM and set "`preburn = true`" and "`full_provision = false`". Boot the VM with these settings.

```
HOST [magma/lte/gateway]$ vagrant up <name>`
```

After the initial boot, fully provision the VM by reverting the changes of the flags in the ansible playbook.

```
HOST [magma/lte/gateway]$ vagrant up <name> --provision && vagrant ssh <name>
```

Fix possible issues (missing packages, changed dependencies, removed deprecations, ...). Delete/adapt steps specifically aimed at the previous OS.

## 1. Add your changes and run smoke test

For feature changes start again with  "`preburn = true`" and "`full_provision = false`".  You can now edit the ansible playbooks to make the changes you want for the VM. The two boot steps are the same as above. Test all features / possible use-cases for the VM.


## 2. Package the VM to create a new base image

The packaging process is done via packer, for installation see https://www.packer.io/downloads. When updating the VM OS: adapt `boot_command`, `iso_url`, `iso_checksum`, etc for the new OS in the corresponding JSON in `orc8r/tools/packer` (some templates can be found [here](https://github.com/chef/bento/tree/main/packer_templates)).

```
HOST [magma/orc8r/tools/packer]$ packer build <JSON-file>.json
```

## 3. Testing the new base image

For Vagrant to know about the base image, it has to be registered first.

```
HOST [magma/lte/gateway]$ vagrant box add path/to/box.box --name <name>
```

Check the list of VMs with vagrant box list and adapt the respective "`vm.box = <name>`" and "`vm.box_version = <version>`" in the `lte/gateway/Vagrantfile` with this information. You may have to remove the `vm.box_version` constraint to get it to run a local box, otherwise there will be a Ruby error.

The VM can now be booted. Perform all the respective unit and/or integration tests in the new environment.

## 4. Publish the build artifact

The Linux Foundation can provide the corresponding token for the upload of the base image to the magmacore account in the vagrant cloud. The upload is done via a script. The VM's name and provider are extracted from the filename and the version number is set to the current date.

```
HOST [magma/orc8r/tools/packer]$ export VAGRANT_CLOUD_TOKEN=<token>
HOST [magma/orc8r/tools/packer]$ ./vagrant-box-upload.sh path/to/box.box
```

The uploaded box must be published/released by a developer holding admin rights to the magmacore Vagrant Cloud account.

## 5. Adapt the Vagrantfile

In order to download the new build by default, a PR containing the new version of the uploaded box in the `lte/gateway/Vagrantfile` is needed.

## 6. Adapt the github workflow caches

The VMs are cached in github to avoid rate limits with the vagrant cloud. The cache keys for the updated VMs have to be updated (new version) for them to be re-cached. Full-text search the repo for `~/vagrant.d/boxes` for occurrences.