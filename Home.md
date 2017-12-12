Welcome to the PhotoKitDemo wiki!

# 1、快速取出相册
**PHFetchResult *smartAlbums = [PHAssetCollection fetchAssetCollectionsWithType:PHAssetCollectionTypeSmartAlbum subtype:PHAssetCollectionSubtypeAny options:nil]**
*     PHAssetCollectionTypeSmartAlbum：All Photos/Portrait/Live Photos/Bursts/Screen Shots/Recently Deleted/Recently Added
*     PHAssetCollectionTypeAlbum: 用户自定义相册／第三方软件创建相册／iCloud创建的共享相册
*     PHAssetCollectionTypeMoment：按照时刻分组
**PHFetchResult *topLevelUserCollections = [PHCollectionList fetchTopLevelUserCollectionsWithOptions:nil];**
    fetchTopLevelUserCollectionsWithOptions取出的相册不包括iCloud共享的相册