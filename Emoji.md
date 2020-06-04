
# EmojiViewController
## Overview
This class is the emoji Menu. It contains recently used section and all emoji section. It allows user to select from either one
- `viewDidLoad()`: initialization for EmojiViewController view
- `setupEmojiModels()`: setup and append emoji models name and ID
- `setupRecentModels()`: setup pre-populated emojis for "RECENTLY USED"
- `numberOfSections(in collectionView: UICollectionView) -> Int`: returns number of collections sections
- `collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int`: returns numbers of cells in each section
- `collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell`: returns a configured cell object that corresponds to the specified item in the collection view. 
- `func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize`: returns customized cell size.
- `collectionView(collecitonView: UICollectionView, numberOfItemsInSection section: Int) -> Int`: returns the number of items in each section
- `collectionView(collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAtIndexPath indexPath: NSIndexPath) -> CGSize`: returns customized header size
- `collectionView(_ collectionView: UICollectionView, viewForSupplementaryElementOfKind kind: String, at indexPath: IndexPath) -> UICollectionReusableView`: returns header label
- `collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath)`: poping up user selected emoji mode from the menu and change recently used emoji list.

# ModeButton
### Overview
This class is emoji button in EditState
- `init(frame: CGRect)`: class initialization
- `init?(coder aDecoder: NSCoder)`: an initializer using the data in decoder
- `initButton()`: initialization for Emoji Button. setup button image
- `buttonPressed()`: activate or deactivate emoji Button
- `activateButton(imageName: String)`: activate emoji Button. change button image
- `deactivateButton(imageName: String)`: deactivate emoji Button. change button image

# ChangeEmojiDelegate
### Overview
This class aimed for passing data between EmojiViewController and HomeViewController
- `changeEmoji(emoji: Emoji)`：function to change emoji 
- `getUpdatedList()->[Emoji]`：returns updated list of recently used emoji

# ListHeaderView
### Overview
This class is customizing header text in section view in EmojiViewController 

# MenuCollectionViewCell
### Overview
This class is customizing ModelImage in emoji menu cell in EmojiViewController 

# Emoji
### Overview
This class is for Emoji Model
- `init(name: String, ID: String)`-: initialize emoji model with its name and ID


