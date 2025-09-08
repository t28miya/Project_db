# Project_db

JICAプロジェクト情報データベース

〇システム概要
JICA プロジェクト情報データベース(以下、本システム)は(株)片平エンジニアリング・インターナショナル(本社 東京都中央区)において
国際協力機構 (以下JICA)の道路、橋梁に係るプロジェクト情報を蓄積し、情報の検索、入力、更新が行えるWeb アプリケーションです。

機能諸元:
 使用言語: HTML:CSS:PHP
 データベース管理システム: Maria DB
 Webサーバソフトウェア: Apache2
 
〇画面設計
 1. 共通画面(ヘッダメニュー、フッタ)
  1.1 ヘッダメニュー
   使用ファイル: head.php
   本システム名及び各画面へのリンクボタンを画面上部に表示する。
  1.2 フッタ
   使用ファイル: foot.php
   画面下部にフッタを表示する。
 2. ホーム画面
  使用ファイル: index.php message.txt
  本システムに関する説明及びお知らせを表示する。
 3. プロジェクト情報検索
  使用ファイル: project_index.php: project_detail.php: project_index_country.php: project_index_region.php: project_index_scheme.php: project_index_word.php
  プロジェクト情報の検索結果及び詳細情報を表示する。
 4. プロジェクト情報入力
  使用ファイル: project_input.php: project_output.php
  プロジェクト情報の新規入力を行う。
 5. プロジェクト情報更新
  使用ファイル: project_update.php: project_update_input.php: project_update_output.php:project_update_country.php: project_update_region.php: project_update_scheme.php: 
  入力したプロジェクト情報に変更があった場合に更新を行う。
 6. リンク集
  使用ファイル: link.php
  関連リンク集の表示
 
〇データベース設計
 設計概要:
  Maria DB 内にデータベース jica_projectdb を作成し、配下に以下5つのデータベーステーブル及びそれらを用いたビューを作成する。
  データベーステーブル
  - country_code
   概要: ISO3166-1 国名コードを用いて、全世界の国名、地域名、コードを格納する。
   テーブル構造:
   カラム名:データ型:説明
   Num:int(11):主キー、各データの番号付け
   Co_jp:text:国名
   Co_end:text:国英語名
   3_code:varchar(3):国名英文字３文字のコード
   2_code:varchar(2):国名英文字2文字のコード
   Region:text:地域名
   ISO_code:text:ISO指定のコード
   
  - scheme_code
   概要: スキーム名を格納するテーブル
   テーブル構造:
   カラム名:データ型:説明
   No:int(11):主キー、各データの番号付け
   Sc_code:int(11):各スキーム名につけるコード番号
   Sc_name:text:スキーム名

  - project_index
   概要: プロジェクト情報の表示に最低限必要な情報を格納する。
   テーブル構造:
   カラム名:データ型:説明
   PJ_num:int(11):主キー、各データの番号付け
   2_code:varchar(2):国名英文字2文字のコード
   Sc_no:int(11):各スキーム名につけるコード番号 
   PJ_title_JP:text: プロジェクト名
   PJ_Start:date:プロジェクト開始年月日
   PJ_end:date:プロジェクト終了年月日

  - project_detail
   概要: プロジェクトに関する詳細情報を格納する。
   カラム名:データ型:説明
   PJ_No: int(11) NOT NULL: 主キー、各データの番号付け
   PJ_eng_title: text NOT NULL: プロジェクト英語名
   PJ_purpose: text NOT NULL: 事業目的
   PJ_site: text NOT NULL: プロジェクトサイト
   Direct_bene: text NOT NULL: 直接受益者
   Indirect_bene: text NOT NULL: 間接受益者
   Budget: text NOT NULL: 総事業費
   C_P: text NOT NULL: 相手国側実施機関
   Input_f_jp_MM: int(11) NOT NULL: 人月
   Input_Exp: text NOT NULL:　専門家派遣
   Training: text NOT NULL: 本邦・第三国研修
   Equip: text NOT NULL: 機材供与
   Act_ex: text NOT NULL: 現地活動費
   Overall_g: text NOT NULL: 上位目標
   Overall_g_index1: text NOT NULL: 指標1
   Overall_g_index2: text NOT NULL: 指標2
   Project_g: text NOT NULL: プロジェクト目標
   Project_g_index1: text NOT NULL: 指標1
   Project_g_index2: text NOT NULL: 指標2
   Output_1: text NOT NULL: 成果1
   Output_2: text NOT NULL: 成果2
   Output_3: text NOT NULL: 成果3
   Output_4: text NOT NULL: 成果4
   Output_5: text NOT NULL: 成果5
   Output_6: text NOT NULL: 成果6
   Output_7: text NOT NULL: 成果7
   Output_8: text NOT NULL: 成果8
   Output_9: text NOT NULL: 成果9
   Output_10: text NOT NULL: 成果10
   Act_1: text NOT NULL: 活動1
   Act_2: text NOT NULL: 活動2
   Act_3: text NOT NULL: 活動3
   Act_4: text NOT NULL: 活動4
   Act_5: text NOT NULL: 活動5
   Act_6: text NOT NULL: 活動6
   Act_7: text NOT NULL: 活動7
   Act_8: text NOT NULL: 活動8
   Act_9: text NOT NULL: 活動9
   Act_10: text NOT NULL: 活動10
 
  - project_filelink
   概要: プロジェクトの報告書のタイトル、リンク情報を格納する。
   カラム名:データ型:説明
   PJ_num: int(11) NOT NULL: 主キー、各データの番号付け
   Shosai_url: text NOT NULL:詳細計画策定調査報告書リンクURL
   Jizen_url: text NOT NULL: 事前評価報告書リンクURL
   Shuryo_url: text NOT NULL: 終了時評価報告書リンクURL
   Jigo_url: text NOT NULL: 事後評価報告書リンクURL
   PFRJ_title_1: text NOT NULL: プロジェクト完了報告書和文 タイトル1
   PFRJ_url_1: text NOT NULL: プロジェクト完了報告書和文 タイトル1 リンクURL
   PFRJ_title_2: text NOT NULL: プロジェクト完了報告書和文 タイトル2
   PFRJ_url_2: text NOT NULL: プロジェクト完了報告書和文 タイトル2 リンクURL
   PFRJ_title_3: text NOT NULL: プロジェクト完了報告書和文 タイトル3
   PFRJ_url_3: text NOT NULL: プロジェクト完了報告書和文 タイトル3 リンクURL
   PFRJ_title_4: text NOT NULL:  プロジェクト完了報告書和文 タイトル4
   PFRJ_url_4: text NOT NULL: プロジェクト完了報告書和文 タイトル4 リンクURL
   PFRJ_title_5: text NOT NULL: プロジェクト完了報告書和文 タイトル5
   PFRJ_url_5: text NOT NULL: プロジェクト完了報告書和文 タイトル5 リンクURL
   PFRE_title_1: text NOT NULL: プロジェクト完了報告書英文 タイトル1
   PFRE_url_1: text NOT NULL: プロジェクト完了報告書英文 タイトル1 リンクURL
   PFRE_title_2: text NOT NULL: プロジェクト完了報告書英文 タイトル2
   PFRE_url_2: text NOT NULL: プロジェクト完了報告書英文 タイトル2 リンクURL
   PFRE_title_3: text NOT NULL: プロジェクト完了報告書英文 タイトル3
   PFRE_url_3: text NOT NULL: プロジェクト完了報告書英文 タイトル3 リンクURL
   PFRE_title_4: text NOT NULL:プロジェクト完了報告書英文 タイトル4
   PFRE_url_4: text NOT NULL: プロジェクト完了報告書英文 タイトル4 リンクURL
   PFRE_title_5: text NOT NULL:プロジェクト完了報告書英文 タイトル5
   PFRE_url_5: text NOT NULL: プロジェクト完了報告書英文 タイトル5 リンクURL
   Guide_manu_title_1: text NOT NULL:ガイドライン・マニュアル タイトル1
   Guide_manu_url_1: text NOT NULL: ガイドライン・マニュアル タイトル1 リンクURL
   Guide_manu_title_2: text NOT NULL: ガイドライン・マニュアル タイトル2
   Guide_manu_url_2: text NOT NULL: ガイドライン・マニュアル タイトル2リンクURL
   Guide_manu_title_3: text NOT NULL:ガイドライン・マニュアル タイトル3
   Guide_manu_url_3: text NOT NULL: ガイドライン・マニュアル タイトル3 リンクURL
   Guide_manu_title_4: text NOT NULL:ガイドライン・マニュアル タイトル4
   Guide_manu_url_4: text NOT NULL: ガイドライン・マニュアル タイトル4 リンクURL
   Guide_manu_title_5: text NOT NULL:ガイドライン・マニュアル タイトル5
   Guide_manu_url_5: text NOT NULL: ガイドライン・マニュアル タイトル5 リンクURL
   Guide_manu_title_6: text NOT NULL:ガイドライン・マニュアル タイトル6
   Guide_manu_url_6: text NOT NULL: ガイドライン・マニュアル タイトル6 リンクURL
   Guide_manu_title_7: text NOT NULL:ガイドライン・マニュアル タイトル7
   Guide_manu_url_7: text NOT NULL: ガイドライン・マニュアル タイトル7 リンクURL
   Guide_manu_title_8: text NOT NULL:ガイドライン・マニュアル タイトル8
   Guide_manu_url_8: text NOT NULL: ガイドライン・マニュアル タイトル8 リンクURL
   Guide_manu_title_9: text NOT NULL:ガイドライン・マニュアル タイトル9
   Guide_manu_url_9: text NOT NULL: ガイドライン・マニュアル タイトル9 リンクURL
   Guide_manu_title_10: text NOT NULL:ガイドライン・マニュアル タイトル10
   Guide_manu_url_10: text NOT NULL:ガイドライン・マニュアル タイトル10 リンクURL
  
  ビュー
  - project_view
  概要: project_indexとcountry_code及びscheme_codeを結合し、プロジェクト情報の概要を表示させるためのビュー
  カラム名:データ型:説明
  No: int(11):主キー、各データの番号付け
  Region: text: 地域名
  Co_jp: text: 国名
  Sc_name: text: スキーム名
  PJ_title_JP: text: プロジェクト名
  PJ_Start: date:プロジェクト開始年月日
  PJ_end: date:プロジェクト終了年月日
  SQL: 
   CREATE VIEW `project_view`  AS 
    select 
     `project_index`.`PJ_num` AS `No`,
     `country_code`.`Region` AS `Region`,
     `country_code`.`Co_jp` AS `Co_jp`,
     `scheme_code`.`Sc_name` AS `Sc_name`,
     `project_index`.`PJ_title_JP` AS `PJ_title_JP`,
     `project_index`.`PJ_Start` AS `PJ_Start`,
     `project_index`.`PJ_end` AS `PJ_end` 
    from (
     (`project_index` join `country_code` on
     ((`project_index`.`2_code` = `country_code`.`2_code`))) 
    join `scheme_code` 
     on((`project_index`.`Sc_no` = `scheme_code`.`Sc_code`))) ;


 - project_detail_view
  概要: 
  カラム名:データ型:説明
  CREATE VIEW `project_detail_view`  AS 
   select 
   `project_view`.`No` AS `No`,
   `project_view`.`Region` AS `Region`,
   `project_view`.`Co_jp` AS `Co_jp`,
   `project_view`.`Sc_name` AS `Sc_name`,
   `project_view`.`PJ_title_JP` AS `PJ_title_JP`,
   `project_view`.`PJ_Start` AS `PJ_Start`,
   `project_view`.`PJ_end` AS `PJ_end`,
   `project_detail`.`PJ_No` AS `PJ_No`,
   `project_detail`.`PJ_eng_title` AS `PJ_eng_title`,
   `project_detail`.`PJ_purpose` AS `PJ_purpose`,
   `project_detail`.`PJ_site` AS `PJ_site`,
   `project_detail`.`Direct_bene` AS `Direct_bene`,
   `project_detail`.`Indirect_bene` AS `Indirect_bene`,
   `project_detail`.`Budget` AS `Budget`,
   `project_detail`.`C_P` AS `C_P`,
   `project_detail`.`Input_f_jp_MM` AS `Input_f_jp_MM`,
   `project_detail`.`Input_Exp` AS `Input_Exp`,
   `project_detail`.`Training` AS `Training`,
   `project_detail`.`Equip` AS `Equip`,
   `project_detail`.`Act_ex` AS `Act_ex`,
   `project_detail`.`Overall_g` AS `Overall_g`,
   `project_detail`.`Overall_g_index1` AS `Overall_g_index1`,
   `project_detail`.`Overall_g_index2` AS `Overall_g_index2`,
   `project_detail`.`Project_g` AS `Project_g`,
   `project_detail`.`Project_g_index1` AS `Project_g_index1`,
   `project_detail`.`Project_g_index2` AS `Project_g_index2`,
   `project_detail`.`Output_1` AS `Output_1`,
   `project_detail`.`Output_2` AS `Output_2`,
   `project_detail`.`Output_3` AS `Output_3`,
   `project_detail`.`Output_4` AS `Output_4`,
   `project_detail`.`Output_5` AS `Output_5`,
   `project_detail`.`Output_6` AS `Output_6`,
   `project_detail`.`Output_7` AS `Output_7`,
   `project_detail`.`Output_8` AS `Output_8`,
   `project_detail`.`Output_9` AS `Output_9`,
   `project_detail`.`Output_10` AS `Output_10`,
   `project_detail`.`Act_1` AS `Act_1`,
   `project_detail`.`Act_2` AS `Act_2`,
   `project_detail`.`Act_3` AS `Act_3`,
   `project_detail`.`Act_4` AS `Act_4`,
   `project_detail`.`Act_5` AS `Act_5`,
   `project_detail`.`Act_6` AS `Act_6`,
   `project_detail`.`Act_7` AS `Act_7`,
   `project_detail`.`Act_8` AS `Act_8`,
   `project_detail`.`Act_9` AS `Act_9`,
   `project_detail`.`Act_10` AS `Act_10`,
   `project_filelink`.`PJ_num` AS `PJ_num`,
   `project_filelink`.`Shosai_url` AS `Shosai_url`,
   `project_filelink`.`Jizen_url` AS `Jizen_url`,
   `project_filelink`.`Shuryo_url` AS `Shuryo_url`,
   `project_filelink`.`Jigo_url` AS `Jigo_url`,
   `project_filelink`.`PFRJ_title_1` AS `PFRJ_title_1`,
   `project_filelink`.`PFRJ_url_1` AS `PFRJ_url_1`,
   `project_filelink`.`PFRJ_title_2` AS `PFRJ_title_2`,
   `project_filelink`.`PFRJ_url_2` AS `PFRJ_url_2`,
   `project_filelink`.`PFRJ_title_3` AS `PFRJ_title_3`,
   `project_filelink`.`PFRJ_url_3` AS `PFRJ_url_3`,
   `project_filelink`.`PFRJ_title_4` AS `PFRJ_title_4`,
   `project_filelink`.`PFRJ_url_4` AS `PFRJ_url_4`,
   `project_filelink`.`PFRJ_title_5` AS `PFRJ_title_5`,
   `project_filelink`.`PFRJ_url_5` AS `PFRJ_url_5`,
   `project_filelink`.`PFRE_title_1` AS `PFRE_title_1`,
   `project_filelink`.`PFRE_url_1` AS `PFRE_url_1`,
   `project_filelink`.`PFRE_title_2` AS `PFRE_title_2`,
   `project_filelink`.`PFRE_url_2` AS `PFRE_url_2`,
   `project_filelink`.`PFRE_title_3` AS `PFRE_title_3`,
   `project_filelink`.`PFRE_url_3` AS `PFRE_url_3`,
   `project_filelink`.`PFRE_title_4` AS `PFRE_title_4`,
   `project_filelink`.`PFRE_url_4` AS `PFRE_url_4`,
   `project_filelink`.`PFRE_title_5` AS `PFRE_title_5`,
   `project_filelink`.`PFRE_url_5` AS `PFRE_url_5`,
   `project_filelink`.`Guide_manu_title_1` AS `Guide_manu_title_1`,
   `project_filelink`.`Guide_manu_url_1` AS `Guide_manu_url_1`,
   `project_filelink`.`Guide_manu_title_2` AS `Guide_manu_title_2`,
   `project_filelink`.`Guide_manu_url_2` AS `Guide_manu_url_2`,
   `project_filelink`.`Guide_manu_title_3` AS `Guide_manu_title_3`,
   `project_filelink`.`Guide_manu_url_3` AS `Guide_manu_url_3`,
   `project_filelink`.`Guide_manu_title_4` AS `Guide_manu_title_4`,
   `project_filelink`.`Guide_manu_url_4` AS `Guide_manu_url_4`,
   `project_filelink`.`Guide_manu_title_5` AS `Guide_manu_title_5`,
   `project_filelink`.`Guide_manu_url_5` AS `Guide_manu_url_5`,
   `project_filelink`.`Guide_manu_title_6` AS `Guide_manu_title_6`,
   `project_filelink`.`Guide_manu_url_6` AS `Guide_manu_url_6`,
   `project_filelink`.`Guide_manu_title_7` AS `Guide_manu_title_7`,
   `project_filelink`.`Guide_manu_url_7` AS `Guide_manu_url_7`,
   `project_filelink`.`Guide_manu_title_8` AS `Guide_manu_title_8`,
   `project_filelink`.`Guide_manu_url_8` AS `Guide_manu_url_8`,
   `project_filelink`.`Guide_manu_title_9` AS `Guide_manu_title_9`,
   `project_filelink`.`Guide_manu_url_9` AS `Guide_manu_url_9`,
   `project_filelink`.`Guide_manu_title_10` AS `Guide_manu_title_10`,
   `project_filelink`.`Guide_manu_url_10` AS `Guide_manu_url_10` 
   from
    ((`project_view` join `project_detail` on
    ((`project_view`.`No` = `project_detail`.`PJ_No`))) 
    join `project_filelink` on
    ((`project_view`.`No` = `project_filelink`.`PJ_num`))) ;
  
  
