Avame Visual Studio ning logime sisse oma Microsofti kontoga. Projekti loomiseks vajuta **File->New->Project**
   

![New project](https://www.upload.ee/image/6790260/new-project.png)
* Leia ASP.NET Web Application, mis kasutab Visual C# keelt. Võid kasutada üleval asetsevat otsinguriba.
* Vali kõige uuem .NET Framework'i versioon.
* Jälgi, et paremas ääres ei oleks linnukest kastis Application Insights.
* Pane projektile meelepärane pealkiri.
* Vali kaust, kuhu soovid projektifaile hakata salvestama.

Järgnevas aknas valime ASP.NET 4.6.1 Templates hulgast **Empty** template'i. Pane kindlasti linnuke MVC nimelisse kasti. Jälgi, et ei oleks linnukest kastis Host in the cloud.

![Creating](https://www.upload.ee/image/6790298/creating.png)

Kui sinu ekraanil ka selline aken avaneb, siis oled edukalt projekti loomisega hakkama saanud. Hea töö!

Ekraani keskel üleval servas on roheline _play_ nupp. Seal saad valida, millist brauserit soovid lehekülje kuvamiseks kasutada. Selle peale vajutades laeb Visual Studio meie lehekülje ja kuvab selle meie valitud brauseris.   
![play](https://www.upload.ee/image/6790792/play-button.png)   
Minul näitab 404 errorit. Kui vaatad natuke Solution Exploreris ringi, siis näed, et ühtegi HTML'i laadset lehekülge ei eksisteeri. See on nii, sest MVC kasutab lehekülgede kuvamiseks kombinatsiooni Controller'itest ja View'dest. Meil neid veel pole.   
**Teeme Controlleri.**
Visual Studio Solution Exploreri all on kaust nimega Controllers. Hea tava on, et kõik controllerid asuvad seal kaustas.
**Parem klõps Controllers kaustal -> Add -> Controller**   
Seejärel pane oma kontrollerile nimi. **Kohustuslik** on, et see nimi lõppeks sõnaga **Controller**. Näiteks: HomeController.   
Muudame äsja tehtud kontrolleri sees olevat meetodit, et saaksime mingi tervituse brauserist kätte.
![](https://www.upload.ee/image/6831513/controller-method.png)
   
Jooksuta uuesti oma projekti brauseris ja peaksid nägema tervitust.