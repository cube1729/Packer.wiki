# CentOS Packer Template Build

## Prerequisites
* Packer
* VirtualBox

## Preparation
Create a directory location to store all components of the template. Within this location create an empty json file, an http subdirectory and a scripts directory.

    mkdir -p centos7/{http,scripts} && touch centos7/centos7.json


## Base packer builder - centos7.json

      