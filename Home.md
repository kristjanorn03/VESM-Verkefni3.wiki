### Verkefni 3.1
   * Hver er helsti munurinn á Character LCDs og Graphical LCDs?
      * Character LCDs eru tilvalin til að sýna texta, Graphical LCDs eru tilvalin til ad sýna myndir og eru þau með mikið stærri skjá
   * Hvað gerir RS pinninn á LCD?
      * leyfir microcontroller að stjórna hvort það vilji sýna gögnin eða einhverju eins og að breyta staðsetningu bendilsins.
   * Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann? 
      * Ef að RW pinninn er ekki settur í ground fer ekkert í LCD skjáinn og sömuleiðis er ekkert hægt að lesa frá honum vegna þess að hann þarf að tengjast til að sýna einhverja mynd eða lesa eitthvað, sama hvort maður ætli að notfæra sér eiginleika pinnanns eða ekki.
   * Hvað er hægt að birta marga stafi í LCD1602?
      * 32 (2*16 í tvær línur)
   * Afhverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!
      * Ástæðan fyrir því af hverju maður þarf að nota nokkra pinna á sama tíma til þess að stýra LCD 1602 er sú að þeir eru að senda gögnin sem skjárinn tekur við og býr til myndir úr þeim.
   * breyttu kóðanum þannig að hann birtir nafnið þitt í línu 1 og settu dagsetningu í línu 2.
   * [hér er niðurstaðan](https://www.youtube.com/watch?v=SnTuQSex8jY)
   * [kóðinn](https://github.com/kristjanorn03/VESM-Verkefni3/blob/master/Verkefni3_1code.ino)
### Verkefni 3.2
   * Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor? 
      *  Stepper motor er ólíkur hefðbundnum DC motor á þann hátt að hann er góður til að fá nákvæma stöðu og er oftast kassalaga og hefur fjóra víra sem koma út úr honum, DC er oftast í formi sívalnings.
   * Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor? 
      * flestir stýrimótorar hafa hamlaða hreyfigetu en eins og servo mótorinn þá er hann góður fyrir nákvæmar hreyfingar, þrátt fyrir að séu sumar tegundir mótorsins hafa ekki þann eiginleika. Líkt og stepper mótor þá er þessi einnig kassalaga.
   * Hvernig er hægt að stjórna í hvora áttina DC mótor snýst? 
      * til að virkja mótorinn þá tengiru aðra hliðina(hlið a) í ground og hina hliðina(hlið b) í jákvæða spennu. Ef þú myndir vilja breyta stefninu þá myndiru einfaldlega svissa frá hliðA-ground og hliðB-volt yfir í hliðA-volt og hliðB-ground.
   * Hvað gerir transistor?
      * Transistor er hannaður til þess að magna upp strauminn og eru þeir allir mismunandi þegar kemur að hvað þeir geta mikið.
   * Hver er munurinn á NPN og PNP transistorum?
      * NPN transistor leyfir rafmagni að að flæða þegar straumur er settur í gegnum hann á meðan PNP gerir nákvæmlega öfugt, s.s stoppar rafmagnið þegar hann er tengdur.
   * Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
      * Það sem PWM pinninn gefur þér er eiginleikinn til að breyta afli sem afhentur er mótornum og þar með hraðann (og oft stefnu) frekar en einfaldlega stjórnun á / af, undir stjórn Arduinoins þíns.
   * Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?
      * transistorinn lætur eins og takki sem stjórnar kraftinum sem er gefinn til mótorsins
   * Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
      *  Maður þarf að nota pwm pinna til að stjórna dc motor vegna þess að hann les skipanir í gegnum pulse width modulation og þess vegna notar maður pinna sem getur sent frá sér slíkt merki.
   * Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?
      * Transistor er notaður til að hafa stjórn á öllum straumnum sem kemur frá dc motornum, viðnámið deyfir straum sem flæðir inn í transistorinn og díóðan verndar arduino-inn eða transistorinn þegar rafmagnið er tekið af motornum.
   * [virkni](https://www.youtube.com/watch?v=AtYsg5GLiEQ)
   * [kóðinn](https://github.com/kristjanorn03/VESM-Verkefni3/blob/master/Verkefni3_2code.ino)
### Verkefni 3.3
   * Hvað er hægt að gera með L293D?
      * það er hægt að keyra 2 mótora samstundis. kemur að góðum notum þegar er notaður með DC motor þar sem hann getur meðal annars látið vélmenni fara fram og aftur. 
   * Hver er munurinn á L293 or L293D?
      *  Helsti munurinn á L293D og L293 er sá að L293D er með innbyggða díóðu og að áframhaldandi straumur í L293 Outputs er 1 Amper á meðan í L293D Outputs er hann 600 mA
   * Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge
      * kóða búturinn er lesinn þannig að enable pin eða pinni 1 H-Bridge byrjar ferlið þannig að mótorinn snúist og er þá á þeim hraða sem speed gefur upp. Síðan eru in1 og in2 pinnarnir stilltir eftir hvaða átt mótorinn á að snúast og þeir verða alltaf að vera öfugt stilltir við hvorn annan til að þess að láta hann snúast.
   * L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
      * +V pinnarnir tveir eru þannig hannaðir að pinni 8 sendir rafmagn á mótorana og pinni 16 útvegar rafmagn fyrir chip rökfræðina.
   * Brushed DC Motor
     * eru notaðir í t.d. þráðlausum borum og jafnvel lestum og bílum. Þessir mótorar eru fínir í það vegna þess að þeir geta verið bæði litlir og stórir og eru þeir skilvirkir og léttleiknir.
   * Brushless DC motor
     * eru notaðir í t.d. drifu og viftum og eru tilvalnir í það þar sem þeir eru hljóðlátir og einfaldir þar sem þeir eru knúnnir áfram af rafrænni orku og gefa ekki frá sér neista eins og Brushless mótorar en það getur ollið vandræðum.
   * Stepper motor
     * tilvalin fyrir mjög nákvæmar hreyfingar og nákvæmin hraða og er notaður í t.d. klukkum, prenturum, 3D prenturum  og róbótum.
   * [kóði](https://github.com/kristjanorn03/VESM-Verkefni3/blob/master/DC-motor-reversing.ino)
   * [virkni](https://www.youtube.com/watch?v=2t7neTzf-VU)
