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

### Attack range : 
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

### Spread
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

### Number of projectiles : 
How many projectiles do you want to be shot at once in one ammo.
The number of projectile is between 0 and 20 to avoid crashes
If value isn't a number, it will be defaulted to 1
If you need reference numbers : 
- shelly : 5
- colt : 1
- bull : 5
- brock : 1
- rico : 1
- barley : 1
- nita : 1
- dynamike : 2
- el_primo : 1
- mortis : 0
- crow : 3
- poco : 4
- bo : 1
- piper : 1
- pam : 1
- tara : 3
- darryl : 5
- penny : 1
- frank : 4
- tick : 1
- leon : 1
- rosa : 3
- carl : 1
- bibi : 1
- eight_bit : 1
- sandy : 3
- piper : 1
- bea : 1
- emz : 5
- mister_p : 1
- max : 1
- jacky : 0
- gale : 6
- nani : 3
- sprout : 1
- surge : 1
- colette : 1

### Number of ammo : 
Number of ammo do you want your brawler to have.
The number of ammo is between 1 and 4 to avoid crashing.
If the value isn't a number, it will default to 3.

### From what brawler do you want the projectile : 
You need to enter the name of the brawler you want the projectile from (as of when I'm writing this, custom projectiles aren't available)
The name must be from the list of brawlers at the start of this page.
If the value isn't part of the list, it will default to shelly.

### Reload Time : 
How much time does your brawler take to reload a single ammo, it's in milliseconds (ms) so 1000 ms = 1 second
The reload time is between 1 ms and 4999 ms to avoid crashing.
(carl is 0 ms but he's special)
If the value isn't a number, it will default to 1000 ms.
Here are reference values from all the brawlers : 
- shelly : 1500
- colt : 1600
- bull : 1600
- brock : 2100
- rico : 1200
- barley : 2000
- nita : 1250
- dynamike : 1700
- el_primo : 800
- mortis : 2400
- crow : 1400
- poco : 1600
- bo : 1700
- piper : 2300
- pam : 1300
- tara : 2000
- darryl : 1800
- penny : 2000
- frank : 800
- tick : 2200
- leon : 1900
- rosa : 1000
- carl : 0
- bibi : 800
- eight_bit : 1500
- sandy : 1800
- piper : 900
- bea : 900
- emz : 2100
- mister_p : 1600
- max : 1300
- jacky : 1800
- gale : 1400
- nani : 1800
- sprout : 1700
- surge : 2000
- colette : 1800

### Damage 
This is the number of damage you want each projectile to do.
The values are for a brawler at Level 1
The damage value is between 0 and 10000 to avoid crashing.
If the value isn't a number, it will default to 1000
Here are reference values from other brawlers : 
- shelly : 300
- colt : 320
- bull : 400
- brock : 1100
- rico : 320
- barley : 680
- nita : 800
- dynamike : 800
- el_primo : 360
- mortis : 900
- crow : 320
- poco : 700
- bo : 520
- piper : 1520
- pam : 260
- tara : 460
- darryl : 240
- penny : 900
- frank : 1200
- tick : 680
- leon : 460
- rosa : 460
- carl : 660
- bibi : 1300
- eight_bit : 320
- sandy : 920
- piper : 800
- bea : 800
- emz : 500
- mister_p : 700
- max : 320
- jacky : 0
- gale : 280
- nani : 700
- sprout : 940
- surge : 1120
- colette : 1000

# Super: 
This is where you will configure your brawler's super.
The values' meaning are the same as the main attack, here you will only find reference values for the super of the different brawlers.

### Damage References : 
Here are the damage values set for every brawler's super (as a reminder, if the super has multiple projectiles, damage may be only per projectile)
Here are the reference values : 
- shelly : 320
- colt : 320
- bull : 800
- brock : 1040
- rico : 320
- barley : 680
- nita : 0
- dynamike : 2200
- el_primo : 800
- mortis : 900
- crow : 320
- poco : 2100
- bo : 1440
- piper : 900
- pam : 0
- tara : 800
- darryl : 400
- penny : 0
- frank : 1200
- tick : 0
- leon : 0
- rosa : 0
- sandy : 0
- carl : 420
- bibi : 900
- eight_bit : 0
- piper : 100
- bea : 100
- emz : 200
- mister_p : 0
- max : 0
- jacky : 0
- gale : 100
- nani : 2000
- sprout : 0
- surge : 1000
- colette : 1000

### Super range reference values : 
Here are the range values set for every brawler's super :
- shelly : 23
- colt : 33
- bull : 33
- brock : 25
- rico : 40
- barley : 28
- nita : 15
- dynamike : 22
- el_primo : 27
- mortis : 30
- crow : 26
- poco : 28
- bo : 26
- piper : 26
- pam : 15
- tara : 20
- darryl : 21
- penny : 15
- frank : 21
- tick : 10
- leon : 0
- rosa : 0
- sandy : 22
- carl : 7
- bibi : 120
- eight_bit : 15
- piper : 27
- bea : 27
- emz : 0
- mister_p : 15
- max : 0
- jacky : 0
- gale : 30
- nani : 10
- sprout : 23
- surge : 0
- colette : 33

### Spread reference values : 
Here are the spread values set for every brawler's super :
- shelly : 100
- colt : 0
- bull : 0
- brock : 160
- rico : 20
- barley : 75
- nita : 0
- dynamike : 0
- el_primo : 0
- mortis : 0
- crow : 0
- poco : 130
- bo : 0
- piper : 0
- pam : 0
- tara : 0
- darryl : 0
- penny : 0
- frank : 130
- tick : 0
- leon : 0
- rosa : 0
- sandy : 0
- carl : 0
- bibi : 0
- eight_bit : 0
- piper : 30
- bea : 30
- emz : 0
- mister_p : 0
- max : 0
- jacky : 0
- gale : 0
- nani : 0
- sprout : 0
- surge : 0
- colette : 0

### Number of projectiles :
Here are the number of projectiles for every brawler's super :
- shelly : 9
- colt : 1
- bull : 0
- brock : 1
- rico : 1
- barley : 1
- nita : 1
- dynamike : 1
- el_primo : 0
- mortis : 1
- crow : 0
- poco : 3
- bo : 1
- piper : 0
- pam : 1
- tara : 1
- darryl : 0
- penny : 1
- frank : 4
- tick : 1
- leon : 0
- rosa : 0
- sandy : 1
- carl : 0
- bibi : 0
- eight_bit : 1
- piper : 7
- bea : 7
- emz : 0
- mister_p : 1
- max : 0
- jacky : 0
- gale : 5
- nani : 1
- sprout : 1
- surge : 0
- colette : 0
