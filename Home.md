# Welcome to the xkb-mac-extra-layouts wiki!

A few steps to edit Xkb layouts

### First add variants into interested layouts

I added two Russian variants

    $ sudo vim /usr/share/X11/xkb/symbols/ru

Find: xkb_symbols "mac"  
Place block after that

```
// Apple layout
// 
// Based on RUU (Russian-Ukrainian United keyboard layout).
// Used some kind of logic. Like: all US layout symbols on number keys sould be
// reachable with AltGr key and stay on the same keys; all arithmetic operators
// are shifted, all somewhat equals to – are not.
// 
// ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┲━━━━━━━━━┓
// │ < ± │ ! ¦ │ " ' │ № ∞ │ % ‰ │ : ÷ │ , ° │ . • │ ; × │ ( { │ ) } │ _ – │ + − ┃        ⌫┃
// │ > § │ 1 ≠ │ 2 @ │ 3 # │ 4 $ │ 5 € │ 6 ^ │ 7 & │ 8 * │ 9 ≤ │ 0 ≥ │ - — │ = ≈ ┃backspace┃
// ┢━━━━━┷━━┱──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┺━━┳━━━━━━┫
// ┃↹       ┃ Й Ø │ Ц Σ │ У Ў │ К   │ Е ™ │ Н   │ Г Ґ │ Ш ⁱ │ Щ Ω │ З ¶ │ Х   │ Ъ Ї ┃      ┃
// ┃tab     ┃ й ø │ ц σ │ у ў │ к ® │ е τ │ н ¥ │ г ґ │ ш ᵢ │ щ ω │ з π │ х ε │ ъ ї ┃      ┃
// ┣━━━━━━━━┻┱────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┴┬────┺┓  ⏎  ┃
// ┃⇬        ┃ Ф   │ Ы І │ В Δ │ А Ƒ │ П   │ Р   │ О   │ Л   │ Д   │ Ж ´ │ Э Є │ Ё | ┃     ┃
// ┃caps     ┃ ф α │ ы і │ в ∂ │ а ƒ │ п γ │ р ₽ │ о ⁄ │ л λ │ д £ │ ж ´ │ э є │ ё \ ┃enter┃
// ┣━━━━━━┳━━┹──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──┲━━┷━━━━━┻━━━━━┫
// ┃⇧     ┃ [ ~ │ Я   │ Ч Ψ │ С ¤ │ М   │ И ₿ │ Т ⁿ │ Ь „ │ Б “ │ Ю ” │ ? ’ ┃             ⇧┃
// ┃shift ┃ ] ` │ я ₴ │ ч ψ │ с © │ м ν │ и β │ т ₙ │ ь µ │ б « │ ю » │ / ʼ ┃         shift┃
// ┗━━━━━┳┻━━━━┳┷━━━━┳┷━━━━━╅─────┴─────┴─────┴─────┴─────╆━━━━━┷┳━━━━┷┳━━━━┻━━━━━━━━━━━━━━┛
//       ┃     ┃     ┃      ┃narrow space   narrow nbspace┃      ┃    ⇮┃
//       ┃ctrl ┃alt  ┃meta  ┃space           nobreak space┃  menu┃altgr┃
//       ┗━━━━━┻━━━━━┻━━━━━━┹─────────────────────────────┺━━━━━━┻━━━━━┛
// 
partial alphanumeric_keys
xkb_symbols "macx" {

//    include "ru(common)"
    name[Group1]= "Russian + Ukrainian-Belorussian layout (Macintosh Extra)";

    key.type[group1]="FOUR_LEVEL";

    key <LSGT> { [ greater,           less,              section,                   plusminus                 ] }; // > < § ±
    key <AE01> { [ 1,                 exclam,            notequal,                  brokenbar                 ] }; // 1 ! ≠ ¦
    key <AE02> { [ 2,                 quotedbl,          at,                        apostrophe                ] }; // 2 " @ '
    key <AE03> { [ 3,                 numerosign,        numbersign,                infinity                  ] }; // 3 № # ∞
    key <AE04> { [ 4,                 percent,           dollar,                    U2030                     ] }; // 4 % $ ‰
    key <AE05> { [ 5,                 colon,             EuroSign,                  division                  ] }; // 5 : € ÷
    key <AE06> { [ 6,                 comma,             asciicircum,               degree                    ] }; // 6 , ^ °
    key <AE07> { [ 7,                 period,            ampersand,                 enfilledcircbullet        ] }; // 7 . & •
    key <AE08> { [ 8,                 semicolon,         asterisk,                  multiply                  ] }; // 8 ; * ×
    key <AE09> { [ 9,                 parenleft,         lessthanequal,             braceleft                 ] }; // 9 ( ≤ {
    key <AE10> { [ 0,                 parenright,        greaterthanequal,          braceright                ] }; // 0 ) ≥ }
    key <AE11> { [ minus,             underscore,        emdash,                    endash                    ] }; // - _ — –
    key <AE12> { [ equal,             plus,              U2248,                     U2212                     ] }; // = + ≈ − (Minus)

    key <AD01> { [ Cyrillic_shorti,   Cyrillic_SHORTI,   oslash,                    Ooblique                  ] }; // й Й ø Ø
    key <AD02> { [ Cyrillic_tse,      Cyrillic_TSE,      Greek_sigma,               Greek_SIGMA               ] }; // ц Ц σ Σ
    key <AD03> { [ Cyrillic_u,        Cyrillic_U,        Byelorussian_shortu,       Byelorussian_SHORTU       ] }; // у У ў Ў
    key <AD04> { [ Cyrillic_ka,       Cyrillic_KA,       registered                                           ] }; // к К ® 
    key <AD05> { [ Cyrillic_ie,       Cyrillic_IE,       Greek_tau,                 trademark                 ] }; // е Е τ ™
    key <AD06> { [ Cyrillic_en,       Cyrillic_EN,       yen                                                  ] }; // н Н ¥ 
    key <AD07> { [ Cyrillic_ghe,      Cyrillic_GHE,      Ukrainian_ghe_with_upturn, Ukrainian_GHE_WITH_UPTURN ] }; // г Г ґ Ґ
    key <AD08> { [ Cyrillic_sha,      Cyrillic_SHA,      U1D62,                     U2071                     ] }; // ш Ш ᵢ ⁱ
    key <AD09> { [ Cyrillic_shcha,    Cyrillic_SHCHA,    Greek_omega,               Greek_OMEGA               ] }; // щ Щ ω Ω
    key <AD10> { [ Cyrillic_ze,       Cyrillic_ZE,       Greek_pi,                  paragraph                 ] }; // з З π ¶
    key <AD11> { [ Cyrillic_ha,       Cyrillic_HA,       Greek_epsilon                                        ] }; // х Х ε 
    key <AD12> { [ Cyrillic_hardsign, Cyrillic_HARDSIGN, Ukrainian_yi,              Ukrainian_YI              ] }; // ъ Ъ ї Ї

    key <AC01> { [ Cyrillic_ef,       Cyrillic_EF,       Greek_alpha                                          ] }; // ф Ф α 
    key <AC02> { [ Cyrillic_yeru,     Cyrillic_YERU,     Ukrainian_i,               Ukrainian_I               ] }; // ы Ы і І
    key <AC03> { [ Cyrillic_ve,       Cyrillic_VE,       partialderivative,         Greek_DELTA               ] }; // в В ∂ Δ
    key <AC04> { [ Cyrillic_a,        Cyrillic_A,        0x1000192,                 0x1000191                 ] }; // а А ƒ Ƒ
    key <AC05> { [ Cyrillic_pe,       Cyrillic_PE,       Greek_gamma                                          ] }; // п П γ 
    key <AC06> { [ Cyrillic_er,       Cyrillic_ER,       U20BD                                                ] }; // р Р ₽ 
    key <AC07> { [ Cyrillic_o,        Cyrillic_O,        U2C7C                                                ] }; // о О ⱼ 
    key <AC08> { [ Cyrillic_el,       Cyrillic_EL,       Greek_lamda                                          ] }; // л Л λ 
    key <AC09> { [ Cyrillic_de,       Cyrillic_DE,       sterling                                             ] }; // д Д £ 
    key <AC07> { [ Cyrillic_o,        Cyrillic_O,        U2044                                                ] }; // о О ⁄ Fraction/Slash 
    key <AC11> { [ Cyrillic_e,        Cyrillic_E,        Ukrainian_ie,              Ukrainian_IE              ] }; // э Э є Є
    key <BKSL> { [ Cyrillic_io,       Cyrillic_IO,       backslash,                 bar                       ] }; // ё Ё \ |

    key <TLDE> { [ bracketright,      bracketleft,       grave,                     asciitilde                ] }; // ] [ ` ~
    key <AB01> { [ Cyrillic_ya,       Cyrillic_YA,       U20B4                                                ] }; // я Я ₴ 
    key <AB02> { [ Cyrillic_che,      Cyrillic_CHE,      Greek_psi,                 Greek_PSI                 ] }; // ч Ч ψ Ψ
    key <AB03> { [ Cyrillic_es,       Cyrillic_ES,       copyright,                 currency                  ] }; // с С © ¤
    key <AB04> { [ Cyrillic_em,       Cyrillic_EM,       Greek_nu                                             ] }; // м М ν 
    key <AB05> { [ Cyrillic_i,        Cyrillic_I,        Greek_beta,                0x10020bf                 ] }; // и И β ₿
    key <AB06> { [ Cyrillic_te,       Cyrillic_TE,       U2099,                     U207F                     ] }; // т Т ₙ ⁿ
    key <AB07> { [ Cyrillic_softsign, Cyrillic_SOFTSIGN, mu,                        doublelowquotemark        ] }; // ь Ь µ „
    key <AB08> { [ Cyrillic_be,       Cyrillic_BE,       guillemotleft,             leftdoublequotemark       ] }; // б Б « “
    key <AB09> { [ Cyrillic_yu,       Cyrillic_YU,       guillemotright,            rightdoublequotemark      ] }; // ю Ю » ”
    key <AB10> { [ slash,             question,          U02BC,                     U2019                     ] }; // / ? ʼ ’ (Apostrophe)

    key <SPCE>  { [ space, U2008, nobreakspace, U202F ] };  // Punctuation, No-Break and Narrow No-Break Spaces

    include "kpdl(comma)"
    include "level3(ralt_switch)"
};

// Bad Apple layout (with Section and Tilde misplaced).
partial alphanumeric_keys
xkb_symbols "badmacx" {

    include "ru(macx)"
    name[Group1]= "Russian + Ukrainian-Belorussian (Bad Mac Layout Extra)";

    key <TLDE> { [ greater,      less,        section, plusminus  ] }; // > < § ±
    key <LSGT> { [ bracketright, bracketleft, grave,   asciitilde ] }; // ] [ ` ~
};
```

And one variant for English(American) layout

    $ sudo vim /usr/share/X11/xkb/symbols/us

Find: xkb_symbols "mac"  
Place block after that

```
partial alphanumeric_keys
xkb_symbols "badmac" {

    include "us(mac)"
    name[Group1]= "English (Bad Mac Layout with LSGT and TLDE missplaced)";

    key <TLDE> { [ section, plusminus,  section,    U2212     ] }; // Minus_Sign
    key <LSGT> { [ grave,   asciitilde, dead_grave, dead_horn ] };
};
```

### Then add created variants to Xkb database

    $ sudo vim /usr/share/X11/xkb/rules/base.lst

Find: mac us: English (Macintosh)  
Place block after that

```
  badmac          us: English (Bad Mac Layout with LSGT and TLDE missplaced)
```

Find: mac ru: Russian (Macintosh)  
Place block after that

```
  macx            ru: Russian + Ukrainian-Belorussian layout (Macintosh Extra)
  badmacx         ru: Russian + Ukrainian-Belorussian (Bad Mac Layout Extra)
```

    $ sudo vim /usr/share/X11/xkb/rules/base.xml

Find: <description>English (Macintosh)</description>  
Place block after that

```
        <variant>
          <configItem>
            <name>badmac</name>
            <description>English (Bad Mac Layout with LSGT and TLDE missplaced)</description>
          </configItem>
        </variant>
```

Find: <description>Russian (Macintosh)</description>  
Place block after that

```
        <variant>
          <configItem>
            <name>macx</name>
            <description>Russian + Ukrainian-Belorussian layout (Macintosh Extra)</description>
          </configItem>
        </variant>
        <variant>
          <configItem>
            <name>badmacx</name>
            <description>Russian + Ukrainian-Belorussian (Bad Mac Layout Extra)</description>
          </configItem>
        </variant>
```

    $ sudo vim /usr/share/X11/xkb/rules/evdev.lst

Find: mac us: English (Macintosh)  
Place block after that

```
  badmac          us: English (Bad Mac Layout with LSGT and TLDE missplaced)
```

Find: mac ru: Russian (Macintosh)  
Place block after that

```
  macx            ru: Russian + Ukrainian-Belorussian layout (Macintosh Extra)
  badmacx         ru: Russian + Ukrainian-Belorussian (Bad Mac Layout Extra)
```

    $ sudo vim /usr/share/X11/xkb/rules/evdev.xml

Find: <description>English (Macintosh)</description>  
Place block after that

```
        <variant>
          <configItem>
            <name>badmac</name>
            <description>English (Bad Mac Layout with LSGT and TLDE missplaced)</description>
          </configItem>
        </variant>
```

Find: <description>Russian (Macintosh)</description>  
Place block after that

```
        <variant>
          <configItem>
            <name>macx</name>
            <description>Russian + Ukrainian-Belorussian layout (Macintosh Extra)</description>
          </configItem>
        </variant>
        <variant>
          <configItem>
            <name>badmacx</name>
            <description>Russian + Ukrainian-Belorussian (Bad Mac Layout Extra)</description>
          </configItem>
        </variant>
```
