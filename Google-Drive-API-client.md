##Description

Google Drive is all-encompassing - it seems like a lot of companies use it to host documents, small datasets and projects.

R doesn't have a Google Drive API client yet. If we did, we could do things like conveniently download/upload datasets and visualisations for other people within our organisation/company/whatever to consume (not everyone uses GitHub). It could also be useful (this is probably an edge case) for people investigating social dynamics and discussions, since google docs comments sections can accrue a lot of discussion, depending on how people use them.

##Necessary features

1. Upload files (including specifying project)
2. Modify their metadata (at the time of upload, and subsequently)
3. Download files (including downloading in specific formats)
4. Download/upload entire projects (if the API allows)
5. Trash, untrash and delete files
6. Modifying the permissions and sharing settings of a file.
7. Retrieve comments/replies associated with a file.

##Endorsements and additional suggestions

1. [Oliver](https://github.com/Ironholds) wrote this and endorses all of it.

##Volunteers and work
[Oliver Keyes](https://github.com/Ironholds) is working on a prototype called "[driver](https://github.com/Ironholds/driver)" and is mostly done - although he'd appreciate some help with getting httr to play nice with file uploads.