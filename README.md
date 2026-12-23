# faba-3d-trade-game
FABA 3D — elevator parts trading game, hosted as a static GitHub Pages site.

## Servis tamiri

Yanıtlanan servis çağrısında istenen yedek parçayı marketten satın al. “Asansöre git” düğmesi oyuncu karakterini tamir noktasına yürütür. Asansörün yanında “Tamiri başlat” düğmesine basıp dört saniyelik tamir animasyonu bitene kadar hareket etme; hareket edersen tamir durur. Tamir bittiğinde parça envanterden düşer ve servis ücreti kasaya eklenir.

Oyuncu WASD/ok tuşlarıyla veya mobil ekrandaki sanal joystick ile hareket edebilir: W/yukarı ileri, S/aşağı geri, A/sol sola, D/sağ sağa gider. Araçta da ileri-geri ve direksiyon aynı ekrandaki yönlere göre çalışır. Sahneyi fareyle/parmakla sürükleyerek kamerayı döndür, fare tekerleği veya iki parmakla yakınlaştır; **Kamera** düğmesi açıyı sıfırlar. Mobilde **Ekran** düğmesi tarayıcı destekliyorsa tam ekrana geçip yatay yön kilidini dener.

Mağazada motor, kapı, pano, halat, regülatör, fotosel, kılavuz rayı, güvenlik freni, sürücü ünitesi ve tahrik kasnağı bulunur. Ürün kartındaki **Taşı** düğmesi veya sahnedeki 3D ürüne tıklama karakteri istasyona götürür; yakındayken E ile parçayı eline alır. Parçayı araca götürüp E ile yükle. Kasadaki ürün modelleri görünür; Merkez Depo'da araç yükünü boşaltıp stoklara ekle, ardından sat veya siparişte kullan. Ürünlerin kütlesi araçtaki 100 kg kapasite hesabına dahildir. Taşırken yavaşlarsın; düşen ürünün kalitesi ve satış değeri azalır.

## Barit üretimi ve taşıma

Haritada Hammadde Tedarik, Merkez Depo ve Barit İmalathanesi ayrı binalardır. Tedarik binasından 1 üretim seti satın al (29 kg kum, 317 g demir, 3 kg çimento; toplam 32,317 kg). Depoda seti eline alıp araca taşı; ağır yük taşırken karakter yavaşlar. E veya ekrandaki etkileşim düğmesi yükü araca koyar. Araç 100 kg taşır ve WASD/ok tuşları ya da mobil joystick ile sürülür.

İmalathaneye gidip araçtan in ve üretim panelinden 1 parti barit üret. 32,317 kg bariti araca yükleyip depoya götür; depoda boşaltıp sat. Hammadde setini elindeyken zıplarsan veya etkileşim düğmesiyle yere bırakırsan ambalajı kırılır. Hasarlı paketi yerden geri alabilirsin; kalite ve satış değeri düşer. Telefonda oyun yatay ekran için tasarlanmıştır.
