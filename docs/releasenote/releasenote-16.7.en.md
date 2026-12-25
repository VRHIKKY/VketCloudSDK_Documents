# Version 16.7.3

## SDK (Editor Extension Tool for Creating Worlds in Unity)

### Fixed Issues

- **VKC Item Object > Pickable**
    - Fixed an issue where "Pickable" was not displayed in the Inspector and items could not be grabbed even after uploading
    - When enabled, you can set the Japanese and English display names, collision detection, bone name, offset position and rotation from the bone, and the size when grabbed

- **VKC Item Object > Circle Shadow**
    - Fixed an issue where circle shadow settings, such as whether it is used and its size, were lost when opening scenes created with SDK 14.5

- **VKC Item Object / VKC Item Field > Force Collider Disable**
    - Fixed an issue where "Force Collider Disable" was not displayed in the Inspector and could not be configured

- **VKC Item Field > Occlusion Mask**
    - Fixed an issue where the "Occlusion Mask" setting was not reflected in the built world
    - Fixed an issue where the setting was not carried over from scenes created with SDK 15.3

- **VKC Item Text Plane > Font Weight**
    - Fixed an issue where "Font Weight" was not displayed in the Inspector and could not be configured (specify a value from 0 to 1000; the default is 400)

- **VKC Setting Player > Enable Click to Move / Despawn Height (Y)**
    - Fixed an issue where "Enable Click to Move" and "Despawn Height (Y)" were not displayed in the Inspector and could not be configured (the defaults are off and -10000, respectively)
