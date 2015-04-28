## Εγκατάσταση

Στον υπολογιστή στον οποίο βρίσκονται τα δεδομένα του σταθμού (ή των σταθμών) κατεβάστε και τρέξτε το pthelma-0.10.6-setup.exe από το https://github.com/openmeteo/pthelma/releases/tag/0.10.6.

## Configuration

Θα πρέπει να ετοιμάσετε ένα αρχείο `loggertodb.conf`. Συνήθως όταν πρόκειται για Davis το βάζω μέσα στο `C:\WeatherLink`. Βάλτε το όπου σας βολεύει. Μπορείτε επίσης να το ονομάσετε όπως θέλετε, αν και συνήθως το `loggertodb.conf` είναι μια χαρά. Μπορείτε να φτιάξετε αυτό το αρχείο με οποιονδήποτε editor, όπως π.χ. με το Notepad.

Το αρχείο αυτό θα πρέπει να ξεκινά από το εξής μπλοκ:

    [General]
    loglevel = INFO
    logfile = C:\CHANGEΜΕ\loggertodb.log
    base_url = https://openmeteo.org/
    user = CHANGEME
    password = CHANGEME

Όπου λέει `CHANGEME` πρέπει να βάλετε κάτι άλλο. Τα `user` και `password` σας τα έχω στείλει με email. Το `logfile` συνήθως όταν πρόκειται για Davis το βάζω μέσα στο C:\WeatherLink, αλλά μπορείτε να το βάλετε όπου σας βολεύει.

Στη συνέχεια του αρχείου θα βάλετε ένα μπλοκ για το μετεωρολογικό σταθμό (αν στον υπολογιστή μαζεύονται δεδομένα πολλών μετεωρολογικών σταθμών, θα βάλετε ένα μπλοκ για κάθε σταθμό). Χωρίστε τα μπλοκ μεταξύ τους με κενή γραμμή. Έχουμε έτοιμα τα μπλοκ για τους μετεωρολογικούς σταθμούς· αντιγράψτε τα από το [κεφάλαιο «Μπλοκ για τους μετεωρολογικούς σταθμούς»](#%CE%9C%CF%80%CE%BB%CE%BF%CE%BA-%CE%B3%CE%B9%CE%B1-%CF%84%CE%BF%CF%85%CF%82-%CE%BC%CE%B5%CF%84%CE%B5%CF%89%CF%81%CE%BF%CE%BB%CE%BF%CE%B3%CE%B9%CE%BA%CE%BF%CF%8D%CF%82-%CF%83%CF%84%CE%B1%CE%B8%CE%BC%CE%BF%CF%8D%CF%82) παρακάτω.

## Δοκιμαστική εκτέλεση

Ανοίγετε ένα command prompt ή ένα powershell και του λέτε το εξής:

     "C:\Program Files\Pthelma\loggertodb.exe" CONFIGURATION_FILE

όπου ως CONFIGURATION_FILE θα προσδιορίσετε το configuration file, π.χ. `C:\WeatherLink\loggertodb.conf`.

Αν όλα πάνε καλά, αυτό θα κάνει αρκετή ώρα γιατί θα ανεβάσει όλα τα δεδομένα. Αν παρουσιάσει κάποιο πρόβλημα που να μην είναι προφανές πώς θα το λύσετε, τότε μου στέλνετε email για να σας δώσω τεχνική υποστήριξη.

Μπορείτε άφοβα να τρέχετε την παραπάνω εντολή όσο συχνά θέλετε. Είναι έξυπνο και ανεβάζει μόνο αυτά που δεν έχει ήδη ανεβάσει (γι' αυτό και οι επόμενες φορές πλην της πρώτης θα είναι πολύ γρηγορότερες).

## Ρύθμιση για να τρέχει μόνο του

Αν η δοκιμαστική εκτέλεση πάει καλά, θα πρέπει να βάλετε το Windows Scheduler να τρέχει τη loggertodb κάθε 10 λεπτά (εναλλακτικά, αν προτιμάτε, μπορείτε να το trigger από το λογισμικό των μετεωρολογικών σταθμών κάθε φορά που κατεβαίνουν δεδομένα. Το WeatherLink δεν νομίζω πως έχει αυτό το feature, ίσως όμως να το έχουν οι Adcon).

## Τεχνική υποστήριξη

anthony@itia.ntua.gr

Για λόγους πληρότητας αναφέρω και την ύπαρξη του [πλήρους manual της loggertodb](http://pthelma.readthedocs.org/en/latest/user/loggertodb.html).

## Μπλοκ για τους μετεωρολογικούς σταθμούς

### Adcon

Ορίστε ολόκληρο το αρχείο για τους Adcon, ως έχει στις 28 Απριλίου 2015 (αν έχουν γίνει αλλαγές μπορεί να είναι ανενημέρωτο).

    [General]
    loglevel = INFO
    logfile = /var/log/pthelma/loggertodb-adcon.log
    base_url = http://openmeteo.org/
    user = CHANGEME
    password = CHANGEME

    [AGIOS SPIRIDON]
    filename = /var/cache/pthelma/agios_spyridon.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9505,9506,9507,0,9512,9509,9511,9510,9508,9513,9514,9515,9516

    [VIGLA]
    filename = /var/cache/pthelma/vigla.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9493,9494,9495,9496,0,9499,9498,9497,9500,9501,9503,9504,9502

    [KAMBI]
    filename = /var/cache/pthelma/kambi.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9529,9530,9531,9532,9533,9535,9534,0,9536,9537,9538,9539,9540

    [KOMMENO]
    filename = /var/cache/pthelma/kommeno.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9517,9518,9519,9521,0,9522,9520,9524,9525,9528,9527,9526,9523

    [KOMPOTI]
    filename = /var/cache/pthelma/kompoti.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9481,9482,9483,9485,9486,9484,9487,0,9488,9489,9490,9491,9492

    [TEI EPIROU]
    filename = /var/cache/pthelma/tei_artas.data
    datafile_format = simple
    delimiter = ,
    date_format = %d/%m/%Y %H:%M:%S
    timezone = Europe/Athens
    nullstr = *
    datafile_fields = 9469,9470,9471,0,9480,9473,9472,0,0,0,9475,9474,9476,9477,9478,9479

### Davis

Σε όλους τους σταθμούς Ντέιβις θα πρέπει να αλλάξετε το `filename` ώστε να είναι η νταϊρέκτορη στην οποία βρίσκονται τα αρχεία .wlk.

Ήπειρος airclub:

    [EPIRUS AIRCLUB]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9408
    outsideTemp = 9409
    windSpeed = 9410
    windDirection = 9411
    rain = 9412
    solarRad = 9413
    soilMoisture1 = 9463
    soilMoisture2 = 9464
    soilMoisture3 = 9465
    soilTemp1 = 9466
    soilTemp2 = 9467
    soilTemp3 = 9468
    timezone = Europe/Athens

Καλόβατος:

    [KALOVATOS]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9380
    outsideTemp = 9381
    windSpeed = 9382
    windDirection = 9383
    rain = 9384
    solarRad = 9385
    soilMoisture1 = 9439
    soilMoisture2 = 9440
    soilMoisture3 = 9441
    soilTemp1 = 9442
    soilTemp2 = 9443
    soilTemp3 = 9444
    timezone = Europe/Athens

Γέφυρα Καλογήρου:

    [KALOGYROS BRIDGE]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9360
    outsideTemp = 9361
    windSpeed = 9362
    windDirection = 9363
    rain = 9364
    solarRad = 9365
    soilMoisture1 = 9421
    soilMoisture2 = 9422
    soilMoisture3 = 9423
    soilTemp1 = 9424
    soilTemp2 = 9425
    soilTemp3 = 9426
    timezone = Europe/Athens

Κόπραινα:

    [KOPRAINA]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9372
    outsideTemp = 9373
    windSpeed = 9374
    windDirection = 9375
    rain = 9376
    solarRad = 9377
    soilMoisture1 = 9433
    soilMoisture2 = 9434
    soilMoisture3 = 9435
    soilTemp1 = 9436
    soilTemp2 = 9437
    soilTemp3 = 9438
    timezone = Europe/Athens

ΤΕΙ Κωστακιών:

    [TEI - KOSTAKAIOI]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9354
    outsideTemp = 9355
    windSpeed = 9356
    windDirection = 9357
    rain = 9358
    solarRad = 9359
    soilMoisture1 = 9415
    soilMoisture2 = 9416
    soilMoisture3 = 9417
    soilTemp1 = 9418
    soilTemp2 = 9419
    soilTemp3 = 9420
    timezone = Europe/Athens

Παντάνασσα:

    [PANTANASSA]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9401
    outsideTemp = 9402
    windSpeed = 9403
    windDirection = 9404
    rain = 9405
    solarRad = 9406
    soilMoisture1 = 9457
    soilMoisture2 = 9458
    soilMoisture3 = 9459
    soilTemp1 = 9460
    soilTemp2 = 9461
    soilTemp3 = 9462
    timezone = Europe/Athens

Φλάμπουρα (Eurofarm):

    [FLABOURA_EUROFARM]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9394
    outsideTemp = 9395
    windSpeed = 9396
    windDirection = 9397
    rain = 9398
    solarRad = 9399
    soilMoisture1 = 9451
    soilMoisture2 = 9452
    soilMoisture3 = 9453
    soilTemp1 = 9454
    soilTemp2 = 9455
    soilTemp3 = 9456
    timezone = Europe/Athens

Φωτεινό:

    [FOTEINO]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9366
    outsideTemp = 9367
    windSpeed = 9368
    windDirection = 9369
    rain = 9370
    solarRad = 9371
    soilMoisture1 = 9427
    soilMoisture2 = 9428
    soilMoisture3 = 9429
    soilTemp1 = 9430
    soilTemp2 = 9431
    soilTemp3 = 9432
    timezone = Europe/Athens

Ψαθοτόπι:

    [PSATHOTOPI]
    filename = C:\WeatherLink\CHANGEME
    datafile_format = wdat5
    outsideHum = 9387
    outsideTemp = 9388
    windSpeed = 9389
    windDirection = 9390
    rain = 9391
    solarRad = 9392
    soilMoisture1 = 9445
    soilMoisture2 = 9446
    soilMoisture3 = 9447
    soilTemp1 = 9448
    soilTemp2 = 9449
    soilTemp3 = 9450
    timezone = Europe/Athens
