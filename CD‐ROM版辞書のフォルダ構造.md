``` text
_____C_______a.htm     # スプラッシュ画面
Royal/
_____C_______a.htm     # メインの辞書画面
└── Contents/
    └── _ht.htm        # frame
    └── appendix/      # 前書きや付録のPDF（9 files）とそのリスト(appendixList.htm)
    └── coWords/       # javascript コード（16 files）
    └── css/           # CSS コード（5 files）
    └── fr/
        └── conju/A-Z/        # 動詞活用表（A0001.htm〜Z7108.htm）
        └── index/
            └── Conju/A-Z/    # 「活用形⇨原形」のリスト集（iA001htm〜iZ003.htm）
            └── Midasi/A-Z/   # 見出し語のリスト集（iA001.htm〜iZ001.htm）
                              # 各エントリーは「open_detail('A-05321','')」など
                              # おそらくentryのidを指定してジャンプする仕組み
            └── Seiku/A-Z/    # 成句のリスト集（iA001〜iZ001.htm）
                              # 各エントリーは「moveSeikuLine('V-00706','3','')」など
                              # 挙動は不明
        └── itemPages/A-Z/    # 辞書データ本体。各エントリーは見出し（X-nnnnn_head.htm）と
                              # 本文（X-nnnnn.htm）の2つで1組
                              # A-00001_head.htm〜Z-00238.htm
    └── help/         # ヘルプ機能用 htm と jpg
    └── images/       # スプラッシュ画像
    └── script/       # itemList.js と itemPage.js
    └── taOnta.htm    # メイン画面の上メニュー部分？
    └── whitePage.htm # メイン画面の下辞書部分の背景？
    └── yellowPage/
        └── Category.htm          # 以下の Midasi, Seiku, Conju の _catalog.htm へのリンク画面
        └── fr/
            └── Conju/
                └── _catalog.htm  # Conju/Grp/X/gX.htm へのリンク集
                └── Grp/A-Z/      # Conju/Trm/*.htm へのリンク集 gA.htm〜gZ.htm
                └── Trm/A-Z/      # index/Conju/X/iX[nnn].htm#uniq[mmm]へのリンク集
                                  # tA001.htm〜tZ003.htm
            └── Midasi/
                └── _catalog.htm  # Midasi/Grp/X/gX.htm へのリンク集
                └── Grp/A-Z/      # Midasi/Trm/*.htm へのリンク集 gA.htm〜gZ.htm
                └── Trm/A-Z/      # index/Midasi/X/iX[nnn].htm#uniq[mmm]へのリンク集
                                  # tA001.htm〜tZ001.htm
            └── Seiku/
                └── _catalog.htm  # Seiku/Grp/X/gX.htm へのリンク集
                └── Grp/A-Z/      # Seiku/Trm/*.htm へのリンク集 gA.htm〜gZ.htm
                └── Trm/A-Z/      # index/Seiku/X/iX[nnn].htm#uniq[mm]へのリンク集
                                  # tA.htm〜tZ.htm
        └── yellowPage.css
    └── zuhan/       # 図版PDF（27 files）と zuhanList.htm
└── FONTS/     # 外字用の 2 つのフォント hatsuonKAT と RoyalMM
               #「2000_^XP_p/」「98se_^Me_p/」の2つのフォルダがあり、
               # XP には otf、Me には ttf 形式で配置してある
```