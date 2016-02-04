### Kravspecifikation

**Funktionskrav**

**Användaren**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna skapa ett konto med användarnamn och lösenord
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)
Fälten för användarnamn och lösenord ska valideras på server
       <br> - Fälten får inte vara tomma
       <br> - Fälten ska innehålla strängar
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna logga in och omdirigeras till sidan för användarkonto

**Sida för användarkonto**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna se alla sina album i en lista
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna klicka på en knapp för att skapa ett nytt album och omdirigeras till sidan för att skapa album
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna klicka på en rad i listan och omdirigeras till sidan för album.

**Sida för att skapa album**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna döpa ett album, skriva in en plats och beskrivning för eventet.
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna spara ett album genom att klicka på en knapp. Indata ska då valideras på server.
     <br>- Fälten får inte vara tomma
     <br>- Fälten ska innehålla strängar

**Sida för specifikt album**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna radera albumet om han/hon är skapare av albumet.
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)När ett album raderas, raderas all data kopplat till albumet. 
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna redigera albumets namn, plats och beskrivning.
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna ladda upp bilder. Både enstaka och i bulk.
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Användaren ska kunna ladda ner bilder. Både enstaka och i bulk.
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png) Bilderna ska zippas före nedladdning.

**Icke funktionella krav**

**Tillgänglighet**
I första hand skapas applikationen för datorer
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Applikationen ska fungera i moderna webbläsare med versionsnummer inte lägre än:
<br>Firefox 35.0
<br>Chrome 40.0
<br>Opera 28
<br>Safari 7.1

**Datalagring**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)All data sparas i MongoDB. Bilder sparas i databasen med en väg till den fysiska bilden. De fysiska bilden lagras på Cloudinary.

**Tekniker**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Applikationen skapas med node och express på server, angular på klientet och MongoDB som databas. 

**Gränssnitt**
<br>![checkmark](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433666692/checkmark_tfzmn4.png)Gränssnittet ska vara enkelt och avskalat med fokus på funktioner. Vikt ska läggas på en självförklarande design.

**Icke avklarade krav**
<br>![red cross](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433668138/red-cross-x-clip-art_cstsdk.jpg) Indata ska valideras på klienten.
     <br>- Fälten får inte vara tomma
     <br>- Fälten ska innehålla strängar
<br>![red cross](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433668138/red-cross-x-clip-art_cstsdk.jpg) Album ska vara sökbara och kunna delas med andra.
<br>![red cross](http://res.cloudinary.com/joszep/image/upload/c_fill,h_25,w_25/v1433668138/red-cross-x-clip-art_cstsdk.jpg) Användaren ska kunna radera bilder om han/hon är skapare av eventet
