**Pod** - could be compared with logical drive (​​https://docs.fairos.fairdatasociety.org/docs/fairOS-dfs/introduction, https://docs.fairos.fairdatasociety.org/docs/fairOS/architecture).

How is the Pod list stored in Swarm?

```
topic = bmtHashString(‘Pods’)

# if you want to upload a new version of pods list, you need to calculate new epochLevel with current time
id = ContentAddressedChunk(topic, epochTime, epochLevel) 

# pods list. If you want to add or remove a pod, you need to modify this content. Indexes are used for getting new wallet with derivation path
content = 'pod_one,1' + "\n" + 'pod_two,2'

# upload pods list with user's account private key
SingleOwnerChunk.upload(accountPrivateKey, id, content) 
```

*epochTime, epochLevel are described in https://www.ethswarm.org/The-Book-of-Swarm.pdf page 249

**Directory** - way of organizing content. A directory can contain nested directories and files. Each directory has its own parent. 

The very first directory has the following metadata. It is required for every Pod. Without it, a pod is not considered valid.

```json

{
    "Meta": {
      "Version": "1",
      "Path": "",
      "Name": "/",
      "CreationTime": "1650893382",
      "ModificationTime": "1650893382",
      "AccessTime": "1650893382",
    },
    "FileOrDirNames": null,
  }
```

Metadata should be uploaded as SOC with private key received with derivation path (```m/44'/61'/0'/index```) and index tied to the pod.

```
# topic is hashed root path symbol
topic = bmtHashString('/')

# root directory metadata could be updated with epochTime and epochLevel
id = ContentAddressedChunk(topic, epochTime, epochLevel) 

# metadata is json that described above. Upload metadata with private key received by derivation path and `index`
SingleOwnerChunk.upload(podPrivateKey, id, metadata) 
```

The following directory (for example "HelloWorld") will have the root directory as its parent and have the following metadata.

```json

{
    "Meta": {
      "Version": "1",
      "Path": "/",
      "Name": "HelloWorld",
      "CreationTime": "1650893382",
      "ModificationTime": "1650893382",
      "AccessTime": "1650893382",
    },
    "FileOrDirNames": null,
  }
```

Uploading metadata of the new directory

```
# topic is hashed full path of directory
topic = bmtHashString('/HelloWorld')

# metadata could be updated with epochTime and epochLevel
id = ContentAddressedChunk(topic, epochTime, epochLevel) 

# metadata is json that described above. Upload metadata with private key received by derivation path and `index`
SingleOwnerChunk.upload(podPrivateKey, id, metadata) 
```

If you are adding a file or directory, then the parent's metadata must be updated inside the `FileOrDirNames` field, the name of the file or directory must be added, prefixed with `_F_` or `_D_` respectively.

New root metadata

```json

{
    "Meta": {
      "Version": "1",
      "Path": "",
      "Name": "/",
      "CreationTime": "1650893382",
      "ModificationTime": "1650893382",
      "AccessTime": "1650893382",
    },
    "FileOrDirNames": ["_D_HelloWorld"],
  }
```

**File** - 

**Block** - 

