# List of Brawlers Available :
Because Brawler Maker only supports Brawl Stars v29, the list of brawlers is limited. The list of following brawlers are also all the possible brawlers when inputting a brawler name in Brawler Maker (for icon, and projectiles)  :
- shelly
- colt
- bull
- brock
- rico
- spike
- barley
- jessie
- nita
- dynamike
- el_primo
- mortis
- crow
- poco
- bo
- piper
- pam
- tara
- darryl
- penny
- frank
- gene
- tick
- leon
- rosa
- carl
- bibi
- eight_bit
- sandy
- bea
- emz
- mister_p
- max
- jacky
- gale
- nani
- sprout
- surge
- colette

# Chosing Csv Type
In Brawler Maker you can choose 2 types of csv files 
1. "Choose Csv Manually" : It's an option for modders who know what they are doing and want to get the csv files at the end instead of a premade apk. Upon using this option, you will need to select your csv_logic and then your localization folder. After you finished your brawler, your csv files will be modified with the new brawler.
2. "Get Csv Automatically" : Using the option, after creating your brawler, you will get a premade apk that should be ready to install and play with containing your custom brawler. Before that, after clicking the button, you will need to click "Result include only normal brawlers" : this button will download the base apk from internet so speed will depend on your internet speed and program may stop responding while downloading the file. You won't have to redownload the file each time but there will always be a delay after clicking the button because Brawler Maker have to transform the download file into a folder.

# Seting up the Brawler's texts
The first step for creating your brawler is chosing it's text.
In Brawler Maker you can choose : 
- It's name
- It's long description
- It's main attack's name
- It's main attack's description
- It's super's name
- It's super's description
Upon filling everything, you will progress to the next step.

#Choosing the Brawler's rarity : 
The next step is just clicking on the rarity you want your brawler to be. (chromatic rarity isn't available to choose)

#Seting up the Brawler's main parameters
In this part you choose the Brawler's main parameters that aren't their attack or super.

Here are the different parameters : 

### Speed : 
The speed value is the speed of your brawler
A speed value is between 1 and 10000 (limited forcefully to try to avoid crashes)
A normal brawler's speed is 720 (nita, poco ...)
A fast brawler's speed is 770 (bull, el primo ...)
A very fast brawler's speed is 820 (crow, leon ...)
If value isn't a number, it will be defaulted to 720

### Health : 
Health value is the health of your brawler at level 1
A health value is between 1 and 30000 (limited forcefully to try to avoid crashes)
If value isn't a number, it will be defaulted to 4000


### Scale:
The scale value is the size of your brawler
A scale value is between 1 and 580 (limited forcefully to try to avoid crashes)
The default scale is 116
(This value wasn't tested a lot, may crash your game if too extreme)
If value isn't a number, it will be defaulted to 116

### Brawler Icon:
The expected text is the name of the brawler you want the icon from. The name should be from the list of brawlers at the top of this page or it will be changed to shelly by default to avoid crashes.

# Main Attack : 
This is where you will configure your brawler's main attack

Here are the different parameters : 

# Attack range : 
This is the range of your attack, it's unit is "approximately 1/3 of a tile"
There isn't limits for this value but beware of crashes.
If you need comparison values, here is every range for every brawler's main attack (not super) : 
- shelly : 23
- colt : 27
- bull : 16
- brock : 30
- rico : 29
- barley : 22
- nita : 18
- dynamike : 22
- el_primo : 9
- mortis : 8
- crow : 26
- poco : 21
- bo : 26
- piper : 30
- pam : 27
- tara : 24
- darryl : 18
- penny : 27
- frank : 18
- tick : 26
- leon : 29
- rosa : 11
- carl : 23
- bibi : 11
- eight_bit : 30
- sandy : 18
- piper : 30
- bea : 30
- emz : 20
- mister_p : 21
- max : 25
- jacky : 10
- gale : 25
- nani : 26
- sprout : 15
- surge : 20
- colette : 26

# Spread
Spread is how wide is your attack, it goes from 0 to 359
If you need reference values, here are every spread value for every brawler's main attack (not super) : 
- shelly : 60
- colt : 0
- bull : 90
- brock : 0
- rico : 15
- barley : 0
- nita : 0
- dynamike : 30
- el_primo : 0
- mortis : 0
- crow : 45
- poco : 130
- bo : 30
- piper : 0
- pam : 60
- tara : 50
- darryl : 80
- penny : 0
- frank : 130
- tick : 0
- leon : 35
- rosa : 130
- carl : 0
- bibi : 300
- eight_bit : 18
- sandy : 80
- piper : 0
- bea : 0
- emz : 80
- mister_p : 0
- max : 30
- jacky : 0
- gale : 0
- nani : 50
- sprout : 30
- surge : 0
- colette : 0


