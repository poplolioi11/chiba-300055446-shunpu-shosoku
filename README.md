# 《醫書春風消息》（杏隱居士，天保六年序，千葉大學附屬圖書館亥鼻分館，國書 300055446） / Isho Shunpū shōsoku — Medical Ethics and Infant Care in Edo Japan (Preface Dated 1835)

《醫書春風消息》是江戶時代杏隱居士論醫者修養與嬰幼兒照護的日文著作，漢文序署天保六年（1835）。作者先談醫者如何對待貧富不同的人家，以及讀書與行醫的關係，繼而分條討論乳母、衣著和家中育兒。書中漢字旁密排假名，可供研究日本兒科史、家庭照護與醫學知識如何傳達給讀者。

一冊 29 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Isho Shunpū shōsoku discusses medical ethics and the care of infants in Edo Japan. Its preface in Literary Chinese dates to 1835. The author, identified as 杏隠居士, considers how physicians treat rich and poor households and why they should continue reading. Sections on wet nurses, clothing and childcare provide evidence for the history of pediatrics and domestic medicine. Small kana glosses show how medical terms were presented to Japanese readers.

All 29 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055446-shunpu-shosoku/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055446) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055446/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055446-shunpu-shosoku)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 29 幅。002 為封面，003 左面起漢文序，006 右面序末署天保六年（1835），左面起「春風消息」。027 左面接跋，028 右面有和歌，左面有書林與製本所刊記。029 為封底。序年不當作刊年。印記和透背情形見[逐幅註](frames.tsv)。

The 29 frames include the front cover in 002, a preface in Literary Chinese beginning on the left in 003, and the shorter heading 春風消息 on the left in 006. The date on the right in 006 refers to the preface. The postscript begins on the left in 027 and continues in 028, which also contains waka and a bookseller’s imprint. Frame 029 shows the back cover.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字，以｜隔左右小行。閱讀本只收有轉錄欄的影幅，略去純假名旁訓，保留正文假名、重文、合文與原有句讀。 逐欄本共 477 欄。閱讀本收 003–028，共 26 幅、477 欄。先右面再左面，各面自右至左。PDF 每行對應一欄，頁邊列原欄號，頁首連至原圖。保留的小字置圓括號。崩字連筆處和細小旁訓易混，請對照原圖。

Read the right side before the left and each side from right to left. The reading edition includes all 26 frames with transcribed columns. Each PDF line identifies its source column. The header links to the source image. Kana in the main text, iteration marks, ligatures and punctuation are retained. Only kana pronunciation glosses are omitted. Other small text appears in parentheses. The column edition preserves small text in 〔 〕 and separates subcolumns with ｜. The symbols 〖 〗 indicate tentative readings and □ an unread character. Cursive joins and small glosses require particular care when comparing the text with the images.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 2409 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 516 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 406 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055446-shunpu-shosoku/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。保留漢文序、正文假名、旁訓、重文和原有標記，抬頭、印記與透背另見幅註。閱讀版省去純旁訓，保留正文假名，不加現代標點。行草連筆的字界及小訓仍有疑讀。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text retains the preface, main-text kana, glosses, iteration marks and original punctuation where visible. Frame notes describe raised headings, seals and show-through. The reading text omits pronunciation glosses and keeps main-text kana without adding modern punctuation. Cursive joins and small glosses remain difficult to distinguish.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-11063，81512。國書資料庫題「医書／春風消息」，作者欄作「杏隠居士」。第 006 幅序末署天保六年，正文題「春風消息」。序年不當作刊年。第 028 幅有書林與製本所字樣。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-11063, 81512. Source DOI 10.20730/300055446. The NIJL catalogue lists 医書／春風消息 under 杏隠居士. Frame 006 gives the preface date and the shorter heading 春風消息. The edition date is unconfirmed. Frame 028 carries bookseller and production information. No library scans are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《醫書春風消息》（杏隱居士，天保六年序，千葉大學附屬圖書館亥鼻分館，國書 300055446） / Isho Shunpū shōsoku — Medical Ethics and Infant Care in Edo Japan (Preface Dated 1835)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055446-shunpu-shosoku/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055446-shunpu-shosoku/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
