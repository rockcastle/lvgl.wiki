_Written for v5.2_

## Genel Bakış

Belirlenen kalınlık ile başlangıç ve bitiş açıları verilmiş bir YAY(ARC) nesnesi çizilmesi.

Açıların ayarlanması için `lv_arc_set_angles(arc(yay), baslangic_acisi, bitis_acisi)` fonksiyonu kullanılır. "0" derece nesnenin alt(taban)'ından başlar ve saat tersi yönde devam eder, açı değerleri [0;360] arasında değerler olmalıdır.

YAY(ARC) nesnesinin sitil(style) ayarlaması için `lv_arc_set_style(arc, LV_ARC_STYLE_MAIN, &style)` fonksiyonu kullanılır.

## Sitil kullanımı
- **line.rounded** bitiş noktasını yuvarlaştırmak için kullanılır (Şeffaflık(opacity) düzgün bir şekilde 1 olarak ayarlanmaz ise çalışmaz)
- **line.width** YAY(ARC) için kalınlık ayarı.
- **line.color** YAY(ARC) için renk ayarı.

## Notlar
-  **genişlik ve boy** YAY(ARC) için aynı olmalıdır.
-  YAY(ARC) **anti-aliasing** i şuan desteklememektedir.

## Örnek

![Arc image](https://raw.githubusercontent.com/wiki/littlevgl/lvgl/img/arc-lv_arc.png)

```c
/*Arcs(yaylar) için sitil oluşturma*/
lv_style_t style;
lv_style_copy(&style, &lv_style_plain);
style.line.color = LV_COLOR_BLUE;           /*Arc color*/
style.line.width = 8;                       /*Arc width*/

/*Arc(yay) oluşturma*/
lv_obj_t * arc = lv_arc_create(lv_scr_act(), NULL);
lv_arc_set_style(arc, LV_ARC_STYLE_MAIN, &style);          /*Use the new style*/
lv_arc_set_angles(arc, 90, 60);
lv_obj_set_size(arc, 150, 150);
lv_obj_align(arc, NULL, LV_ALIGN_CENTER, 0, 0);

/*Bir önceki arc(yay)'ı kopyalayıp farklı açılarda ve boyutta arc(yay) oluşturma*/
arc = lv_arc_create(lv_scr_act(), arc);
lv_arc_set_angles(arc, 90, 20);
lv_obj_set_size(arc, 125, 125);
lv_obj_align(arc, NULL, LV_ALIGN_CENTER, 0, 0);

/*Bir önceki arc(yay)'ı kopyalayıp farklı açılarda ve boyutta arc(yay) oluşturma*/
arc = lv_arc_create(lv_scr_act(), arc);
lv_arc_set_angles(arc, 90, 310);
lv_obj_set_size(arc, 100, 100);
lv_obj_align(arc, NULL, LV_ALIGN_CENTER, 0, 0);
```