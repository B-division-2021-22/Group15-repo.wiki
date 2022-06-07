# 2.1 Establishing functions
 Table 1:List of all identified functions

|Sl.No|Functions|
|-----|---------|
|01|Position of launcher|
|02|Give direction|
|03|Sense/receive command|
|04|Set angle|
|05|Store bullet|
|06|Speed of bullet|
|07|Take 1 bullet at a time|
|08|Shoot the object|
# 2.2  Function Tree
|![Screenshot (22)](https://user-images.githubusercontent.com/105428024/172056843-5df5745c-f5a9-4acf-b53e-b369e67bd7d5.png)|

                                       Fig1:function tree 

# 2.3 Function Clustering 

![function clustering](https://user-images.githubusercontent.com/105427199/171613443-9dc07fcf-706d-442d-9085-0b9ffea3c648.png)

                                      fig2:Function clustering

# 2.4 Sub Systems Identified

1. Moving Unit
2. Launching Unit
3. Storage Unit
4. Indication Unit

# 2.5 Establishing means-Morphological Chart 
|Sl.no|Functions|Mean 1|Mean 2|Mean 3|Picture1|Picture2|Picture3|
|-----|---------|------|------|------|----|----|----|
|1|Movement of launcher|RC|wifi|bluetooth|<img src="https://user-images.githubusercontent.com/105427686/171909963-092ba531-6e62-46df-9d76-9ed4aa89acaf.jpg" height ="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171910083-769aa9c9-a825-41c8-9db1-01b8819f1a1b.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171910300-ca47fffe-c075-476b-9edc-a97dadf14aff.jpg" height="300" width="300">|
|2|Angle of launcher|Servo motor|Pulley mechanism|gear mechanism|<img src="https://user-images.githubusercontent.com/105427686/171908403-35d45612-7054-4019-a1e0-7c31c84dfb0f.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171879384-012ec696-4db1-4c81-b160-19a58052a735.gif" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171909281-b2d8ccf0-c273-4a39-a3fc-ab490378ba9c.jpg" height="300" width="300">|
|3|Storage of bullet|Cylindrical|rectangular|Trapezium|<img src="https://user-images.githubusercontent.com/105427686/171910682-cc8f1ca6-aeac-48cf-a7bd-9fa6cd2b95a1.png" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171910834-6c2ae77e-556c-433d-bd9a-9feefeffb995.png" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171911142-42ac4dd0-f6c9-49c4-b4c0-d82eac067fce.jpg" height="300" width="300">|
|4|Wheels|Belt mechanism|Macenum Tyres|Rubber wheels|<img src="https://user-images.githubusercontent.com/105427686/172209954-e41c3c12-9603-471c-b52c-e9ca107d6494.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171911648-820b2e0f-e9b1-44b8-8f22-faadc83fb302.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171911810-bc171f23-d01e-402d-89a2-f72d09912d36.jpg" hight="300" width="300">|
|5|Indication|LED lights|Speaker|Buzzer|<img src="https://user-images.githubusercontent.com/105427686/171915037-2d083782-585b-4c42-9bd6-6e22975a405e.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171915202-73123875-bb88-47bc-a160-5f589028dfb5.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171915451-5aacf457-de21-4794-829b-13ac2bfb90c5.jpg" height="300" width="300">|
|6|Body|Metal|Plastic|Fibres|<img src="https://user-images.githubusercontent.com/105427686/171915930-2b91d863-7b65-4758-8b98-342b407fa32f.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171916761-38107b0d-1686-42ca-a346-4421e516d5be.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171916109-c5aa0742-1414-4a3c-9c02-168bba2431db.jpg" height="300" width="300">|
|7|Type of bullet|Plastic|Rubber|Foam|<img src="https://user-images.githubusercontent.com/105427686/171917004-1dcfa5ad-bd84-4290-94d3-3a8f57ee687e.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171917724-bce1287f-4422-4f10-86af-16f4fecf4201.jpeg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171917856-cb6c73e1-4ac3-4225-bbde-edcd3ac01691.jpg" height="300" width="300">|
|8|Controller|Arduino AtMega 2560|NODE Mcu|Arduino UNO|<img src="https://user-images.githubusercontent.com/105427686/171917992-ad46201c-23d5-4cb2-b285-03ff26fce2d6.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171918172-f37faf64-0481-418f-9fab-73cc096b8077.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105427686/171918509-e6723a09-1b3a-4750-9d00-d78b294b882a.jpg" heigth="300" width="300">|
|9|Shooting of bullet(launcher)|Spring mechanism| Gear motor | Stepper motor|<img src="https://user-images.githubusercontent.com/105428024/172199554-bef86942-2cae-4519-b936-5c0335a47bad.png" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105428024/172199714-8ababb74-25da-4915-b284-b3fc5bb89dea.jpg" height="300" width="300">|<img src="https://user-images.githubusercontent.com/105428024/172199929-3065b97f-383c-40ad-bef6-52015a1ac408.jpg" height="300" width="300">|

                   Fig3:morphological chat 

# 2.6 concept generation

# 2.6.1 concept 1
|<img src="https://user-images.githubusercontent.com/105427686/172289246-7a6bd9cd-036c-4ad3-88f0-7d7dce8a5ac6.png" height="700" width="700">|


                                        Fig 5:conceptual design 1

               
# 2.6.2 Concept 2

|<img src="https://user-images.githubusercontent.com/105427686/172290425-6d981f05-f477-4d59-80f1-41d66493f42a.jpg" height="700" width="700">|


                                    Fig 5:conceptual design 2

# 2.6.3 Concept 3

|<img src="https://user-images.githubusercontent.com/105428024/172003593-0915e358-b8dd-4ed6-b76f-a8301bda894c.jpeg" height =700 width=700>|

                                  Fig 6:conceptual design 3


# 2.6.4 Concept 4

|<img src="https://user-images.githubusercontent.com/105428024/172003509-aa8dde7a-6cd0-4b71-82e6-34146b329d58.jpg" height=700 width=700>|


                                     Fig 7. Conceptual Design 4


