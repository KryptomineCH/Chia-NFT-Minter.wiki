# Collection Logo and Banner
It is recommended to put the collection-logo and the collection-banner into the folder right away.  
If you do not have a collection banner & logo right away, don't worry! The application will automatically place a placeholder file into your folder which you can replace at any given time.
![image](https://user-images.githubusercontent.com/117320700/206050947-a27d51c7-6cdb-4196-bb85-87318c769d5b.png)
### recommendations:
- The Banner must have the Word `Banner` in its Name.
- The Banner Aspect ratio is recommended to be 2:1
- The Logo/Collection Icon must have the Word "Logo" in its Name.
- The Logo is recommended to be square

# Start the application for the first time
You will be greeted with a small info stating that no missing NFT's have been found:  
![image](https://user-images.githubusercontent.com/117320700/206051247-e99daf30-1a6f-4eab-a73f-63eb7e492e8c.png)  
Additionally, you may notice Folders beeing created in the Background. But more on that Later.

The application should greet you with the Colection overview page.  
if you set the logo and banner file correctly, it should be displayed:  
![image](https://user-images.githubusercontent.com/117320700/206052181-b18b3bae-f288-4354-b9b2-d4439e1f3e1d.png)
in case you dont have Header/Banner yet or the Software didnt recognize them, you will find the Placeholder images:  
![image](https://user-images.githubusercontent.com/117320700/206052417-efe92fa9-507c-40bc-a8af-f8ea88439934.png)

# Add Images to the Collection  
Upon start of the application, Cia Minter generates a specific directory Structure:  
![image](https://user-images.githubusercontent.com/117320700/206151519-98ed9343-0f6e-47fe-ba0b-f270986a12ba.png)
Place the nft Images which you have ready into the `final` folder:  
![image](https://user-images.githubusercontent.com/117320700/206151712-3879450c-d158-46f0-9dd9-78a03158c696.png)

# Ntorage.NFT Api Key  
The NFT.Storage api key is required in order to upload nft-Mmdia files to nft.storage
## Set the API Key
First of all, your application needs a storage.nft key to be able to actually upload the collection banner & website as well als the Media Files later on to NFT.Storage. The Application will remind you when you try to do an action which requires an API Connection (for example saving the Collection Information)  
If you dont have a Key yet: [How to obtain an NFT.Storage Api Key](https://github.com/KryptomineCH/Chia-NFT-Minter/wiki/How-to-Obtain-NFT.Storage-api-keys  )  
Head over to the `Settings`-Tab, insert your API KEY and click set!
![image](https://user-images.githubusercontent.com/117320700/206054292-500dc7a9-f4fb-4c96-a147-54ef9a450d5f.png)
## API Keyfile  
The Application encrypts the API key and stores the Encrypted key in the Collection with the file `api.id`  
The file can only be used on that machine / user and is otherwise unusable. If you switch computer or components you may have to set the api key again.
To see the File, perhaps you have to enable hidden files:
![image](https://user-images.githubusercontent.com/117320700/206056672-76622ef4-83f8-4796-bf00-29734d6f9cb5.png)

You can copy this file over to other collections in order to skip the setup in other collections.

# Generating the Collection Information  
**`WARNING:`** Once the first nfts of the collection are minted, it is strongly recommended to not change the Collection Information anymore!  
The behavior on explorer pages is kind of untested. Most update their informatoin only once (from the first nft of the collection)  
**`WARNING:`** make sure your NFT.Storage API Key is set up *FIRST*  
Within the collection page, things should be fairly self explanatory.  
### Collection Name & Description  
Enter a description which the Customer will see about the collection:  
![image](https://user-images.githubusercontent.com/117320700/206058237-03102a81-97c8-4692-9d70-af62b230ad0a.png)

### Collection ID  
This is a unique identifier of your collection.  
The Software will automatically generate a unique identifier (UUID) for you. Do not change this unless you know what you are doing!  
When you edit an Existing collection, the Software should find the UUID of the collection automatically.  

### Series Total  
This is the amount of images  which your collection should have in the end. In case you have all images already, it should count automatically, unless you saved the Collection Information already. It is very important that the count of images is same on all information hence it is only counted automatically at the point of first saving.  
![image](https://user-images.githubusercontent.com/117320700/206059701-0f46a273-8985-4da6-8449-ce7d06607fe2.png)

### Attributes  
The collection will be initialized with 3 social media attributes. You can remove them with the red `X` or add custom attributes with the `Add Attribute` Button.
the attributes `Baner` & `Logo` are automatic attributes and should not be handled manually. They are there to see if the Upload to NFT.Storage was successful.

### Saving  
Click `Save` to save the collection information.  
- ChiaMinter will automatically update Collection Information in all unminted NFT's (this is important, because the information may not change after an nft has been minted.  
If you still wish to Proceed, you need to delete the rpc-files from the rpc folder first
- Chiaminter will atomatically check the local logo and banner against the version currently stored on nft.storage and update the files on nft.storage.  
**WARNING:** Once the first nfts of the collection are minted, it is strongly recommended to not change the logo anymore (as counts for all metadata information) The behavior on explorer pages is kind of untested. Most update their informatoin only once (from the first nft of the collection)  
If the Upload was successful, you will find their NFT.Storage Links automatically added. You can enter the Link in a Webbrowser and see the uploaded image which is then on the filecoin Blockchain:  
![image](https://user-images.githubusercontent.com/117320700/206061376-26b3e509-6941-4f01-988a-368cf1f2cb77.png)
