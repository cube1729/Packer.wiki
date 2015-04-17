# CentOS Packer Template for Vagrant

## Prerequisites
* Packer
* VirtualBox

## Preparation
Create a directory location to store all components of the template. Within this location create an empty json file, an http subdirectory and a scripts directory.

    mkdir -p centos7/{http,scripts} && touch centos7/centos7.json


## Base packer builder - centos7.json

    {
       "builders": [
          {
             "type": "virtualbox-iso",
             "guest_os_type": "RedHat_64",
             "iso_checksum": "e3afe3f1121d69c40cc23f0bafa05e5d",
             "iso_checksum_type": "md5",
             "iso_url": "http://centos.openitc.uk/7.0.1406/isos/x86_64/CentOS-7.0-1406-x86_64-Minimal.iso",
             "ssh_username": "vagrant",
             "ssh_password": "vagrant",
             "disk_size": 20480,
             "shutdown_command": "sudo -S shutdown -P now"
          }
       ]
    }

This template is a basic builder that will download the ISO and launch a VirtualBox Centos machine but does not create any artefacts.

It is a good idea to run `packer build centos7.json` in order to download the ISO in preparation. 

