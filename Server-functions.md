### StartMapVote(mapvote_tbl)
* mapvote_tbl : example :
```
{
            time = 20,
            maps = {
                zm_kino_der_toten = {
                    path = "zm-kino-der-toten::zm_kino_der_toten",
                    UI_name = "Kino Der Toten",
                    image = "../../../../../../../Server/Assets/zm-kino-der-toten/zm_kino_der_toten/zm_kino_der_toten.jpg",
                },
                zm_nacht_der_untoten = {
                    path = "zm-nacht-der-untoten::nacht_der_untoten",
                    UI_name = "Nacht Der Untoten",
                    image = "../../../../../../../Server/Assets/zm-nacht-der-untoten/nacht_der_untoten/nacht_der_untoten.jpg",
                },
                BlankMap = {
                    path = "nanos-world::BlankMap",
                    UI_name = "BlankMap",
                    image = "images/missing.png",
                },
            }
        }
```
#### Returns true on mapvote start, false when mapvote start failed

### IsInMapVote()
#### Returns if a mapvote was started