
# Smaug API Service

These top-level north-bound APIs expose Application Data Protection
services to the Smaug user.

The purpose of the services is to maximize flexibility and accommodate
for (hopefully) any kind of protection for any type of resource, whether
it is a basic OpenStack resource (such as a VM, Volume, Image, etc.) or
some ancillary resource within an application system that is not managed
in OpenStack (such as a hardware device, an external database, etc.).

## Plan API

This API enables the Smaug user to access the protection Plan registry
and do the following operations:

-  Plan CRUD.
-  List Plans.
-  Starting and suspending of plans.

## Automatic Operation API

This API enables the Smaug user to manage protection Operations:

-  Create a checkpoint for a given Protection Plan.
-  Delete unneeded checkpoints from the provider.
-  Status on a given Operation ID.

## Checkpoint API

This API enables the Smaug user to access and manage the checkpoints stored
in the protection provider:

-  List all checkpoints given a Bank ID.
-  Show Information on a given a checkpoint ID.
-  Delete a checkpoint.
-  Create a checkpoint.

## Restore API
This API enables the Smaug user restore a checkpoint on to a restore target:

-  List all restorations finished and in progress.
-  Show Information on a given a restoration.
-  Create restored system from a checkpoint.