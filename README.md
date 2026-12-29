Last updated: 2026-12-02

# مكتبة construct للغة APL

محلل البيانات الثنائية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `construct`.

## التثبيت

```
عمار مكتبة تحميل construct
```

أو من داخل مشروعك:

```apl
استورد construct
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `construct`، فلازم تكون متسطبة:

```
pip install construct
```

## الكلمات اللي بتضيفها

**255 عنصراً عربياً** (الدوال: 223، الثوابت: 32).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كونستركت_ديبوج_بروب` | `construct.debug.Probe` | دالة |
| `كونستركت_ديبوج_بروب_برينتاوت` | `construct.debug.Probe.printout` | دالة |
| `كونستركت_ديبوج_ديبوجير` | `construct.debug.Debugger` | دالة |
| `كونستركت_ديبوج_ديبوجير_هاندل_يكسك` | `construct.debug.Debugger.handle_exc` | دالة |
| `كونستركت_كور_C_نص` | `construct.core.CString` | دالة |
| `كونستركت_كور_أعلام_ينوم` | `construct.core.FlagsEnum` | دالة |
| `كونستركت_كور_إيقاف_فيلد_خطأ` | `construct.core.StopFieldError` | دالة |
| `كونستركت_كور_إيقاف_يف` | `construct.core.StopIf` | دالة |
| `كونستركت_كور_ابحث` | `construct.core.Seek` | دالة |
| `كونستركت_كور_اتحاد` | `construct.core.Union` | دالة |
| `كونستركت_كور_اتحاد_خطأ` | `construct.core.UnionError` | دالة |
| `كونستركت_كور_ادابتاتيون_خطأ` | `construct.core.AdaptationError` | دالة |
| `كونستركت_كور_ادابتير` | `construct.core.Adapter` | دالة |
| `كونستركت_كور_اري` | `construct.core.Array` | دالة |
| `كونستركت_كور_اطّلع` | `construct.core.Peek` | دالة |
| `كونستركت_كور_افتراضي` | `construct.core.Default` | دالة |
| `كونستركت_كور_اليجنيد` | `construct.core.Aligned` | دالة |
| `كونستركت_كور_اليجنيد_ستروكت` | `construct.core.AlignedStruct` | دالة |
| `كونستركت_كور_باديد` | `construct.core.Padded` | دالة |
| `كونستركت_كور_باديد_نص` | `construct.core.PaddedString` | دالة |
| `كونستركت_كور_بادينج` | `construct.core.Padding` | دالة |
| `كونستركت_كور_بادينج_خطأ` | `construct.core.PaddingError` | دالة |
| `كونستركت_كور_باسكال_نص` | `construct.core.PascalString` | دالة |
| `كونستركت_كور_بايتات` | `construct.core.Bytes` | دالة |
| `كونستركت_كور_بايتات_IO_ويث_وفسيتس` | `construct.core.BytesIOWithOffsets` | دالة |
| `كونستركت_كور_بايتات_IO_ويث_وفسيتس_ابحث` | `construct.core.BytesIOWithOffsets.seek` | دالة |
| `كونستركت_كور_بايتات_IO_ويث_وفسيتس_تيل` | `construct.core.BytesIOWithOffsets.tell` | دالة |
| `كونستركت_كور_بايتات_IO_ويث_وفسيتس_فروم_ريدينج` | `construct.core.BytesIOWithOffsets.from_reading` | دالة |
| `كونستركت_كور_بايتات_ينتيجير` | `construct.core.BytesInteger` | دالة |
| `كونستركت_كور_بروسيس_دوّر_يسار` | `construct.core.ProcessRotateLeft` | دالة |
| `كونستركت_كور_بروسيس_كسور` | `construct.core.ProcessXor` | دالة |
| `كونستركت_كور_بريفيكسيد` | `construct.core.Prefixed` | دالة |
| `كونستركت_كور_بريفيكسيد_اري` | `construct.core.PrefixedArray` | دالة |
| `كونستركت_كور_بوينتير` | `construct.core.Pointer` | دالة |
| `كونستركت_كور_بيت_ستروكت` | `construct.core.BitStruct` | دالة |
| `كونستركت_كور_بيت_سوابيد` | `construct.core.ByteSwapped` | دالة |
| `كونستركت_كور_بيتس_سوابيد` | `construct.core.BitsSwapped` | دالة |
| `كونستركت_كور_بيتس_ينتيجير` | `construct.core.BitsInteger` | دالة |
| `كونستركت_كور_بيتويس` | `construct.core.Bitwise` | دالة |
| `كونستركت_كور_بيتويسابل_نص` | `construct.core.BitwisableString` | دالة |
| `كونستركت_كور_بيتيويس` | `construct.core.Bytewise` | دالة |
| `كونستركت_كور_تدفق_ابحث` | `construct.core.stream_seek` | دالة |
| `كونستركت_كور_تدفق_اقرأ` | `construct.core.stream_read` | دالة |
| `كونستركت_كور_تدفق_اقرأ_ينتير` | `construct.core.stream_read_entire` | دالة |
| `كونستركت_كور_تدفق_اكتب` | `construct.core.stream_write` | دالة |
| `كونستركت_كور_تدفق_تيل` | `construct.core.stream_tell` | دالة |
| `كونستركت_كور_تدفق_حجم` | `construct.core.stream_size` | دالة |
| `كونستركت_كور_تدفق_خطأ` | `construct.core.StreamError` | دالة |
| `كونستركت_كور_تدفق_يسيوف` | `construct.core.stream_iseof` | دالة |
| `كونستركت_كور_ترانسفورميد` | `construct.core.Transformed` | دالة |
| `كونستركت_كور_تسلسل` | `construct.core.Sequence` | دالة |
| `كونستركت_كور_تشيك` | `construct.core.Check` | دالة |
| `كونستركت_كور_تشيك_خطأ` | `construct.core.CheckError` | دالة |
| `كونستركت_كور_تشيكسوم` | `construct.core.Checksum` | دالة |
| `كونستركت_كور_تشيكسوم_خطأ` | `construct.core.ChecksumError` | دالة |
| `كونستركت_كور_تونيل` | `construct.core.Tunnel` | دالة |
| `كونستركت_كور_تيرميناتيد_خطأ` | `construct.core.TerminatedError` | دالة |
| `كونستركت_كور_تيميستامب` | `construct.core.Timestamp` | دالة |
| `كونستركت_كور_تيميستامب_ادابتير` | `construct.core.TimestampAdapter` | دالة |
| `كونستركت_كور_تيميستامب_خطأ` | `construct.core.TimestampError` | دالة |
| `كونستركت_كور_ثابت_سيزيد` | `construct.core.FixedSized` | دالة |
| `كونستركت_كور_جريدي_مدى` | `construct.core.GreedyRange` | دالة |
| `كونستركت_كور_جريدي_نص` | `construct.core.GreedyString` | دالة |
| `كونستركت_كور_راو_انسخ` | `construct.core.RawCopy` | دالة |
| `كونستركت_كور_راو_انسخ_خطأ` | `construct.core.RawCopyError` | دالة |
| `كونستركت_كور_روتاتيون_خطأ` | `construct.core.RotationError` | دالة |
| `كونستركت_كور_ريبوفيريد` | `construct.core.Rebuffered` | دالة |
| `كونستركت_كور_ريبويلد` | `construct.core.Rebuild` | دالة |
| `كونستركت_كور_ريستريم_بيانات` | `construct.core.RestreamData` | دالة |
| `كونستركت_كور_ريستريميد` | `construct.core.Restreamed` | دالة |
| `كونستركت_كور_ريناميد` | `construct.core.Renamed` | دالة |
| `كونستركت_كور_ستروكت` | `construct.core.Struct` | دالة |
| `كونستركت_كور_سليسينج` | `construct.core.Slicing` | دالة |
| `كونستركت_كور_سوبكونستروكت` | `construct.core.Subconstruct` | دالة |
| `كونستركت_كور_سويتش` | `construct.core.Switch` | دالة |
| `كونستركت_كور_سويتش_خطأ` | `construct.core.SwitchError` | دالة |
| `كونستركت_كور_سيزيوف_خطأ` | `construct.core.SizeofError` | دالة |
| `كونستركت_كور_سيفير_خطأ` | `construct.core.CipherError` | دالة |
| `كونستركت_كور_سيليكت` | `construct.core.Select` | دالة |
| `كونستركت_كور_سيليكت_خطأ` | `construct.core.SelectError` | دالة |
| `كونستركت_كور_سينجليتون` | `construct.core.singleton` | دالة |
| `كونستركت_كور_صفّي` | `construct.core.Filter` | دالة |
| `كونستركت_كور_فاليداتور` | `construct.core.Validator` | دالة |
| `كونستركت_كور_فاليداتيون_خطأ` | `construct.core.ValidationError` | دالة |
| `كونستركت_كور_فهرس_فيلد_خطأ` | `construct.core.IndexFieldError` | دالة |
| `كونستركت_كور_فورمات_فيلد` | `construct.core.FormatField` | دالة |
| `كونستركت_كور_فورمات_فيلد_خطأ` | `construct.core.FormatFieldError` | دالة |
| `كونستركت_كور_فوكوسيد_تسلسل` | `construct.core.FocusedSeq` | دالة |
| `كونستركت_كور_كانسيل_بارسينج` | `construct.core.CancelParsing` | دالة |
| `كونستركت_كور_كرر_خطأ` | `construct.core.RepeatError` | دالة |
| `كونستركت_كور_كرر_ونتيل` | `construct.core.RepeatUntil` | دالة |
| `كونستركت_كور_كسول` | `construct.core.Lazy` | دالة |
| `كونستركت_كور_كسول_اري` | `construct.core.LazyArray` | دالة |
| `كونستركت_كور_كسول_باوند` | `construct.core.LazyBound` | دالة |
| `كونستركت_كور_كسول_ستروكت` | `construct.core.LazyStruct` | دالة |
| `كونستركت_كور_كسول_قائمة_كونتينير` | `construct.core.LazyListContainer` | دالة |
| `كونستركت_كور_كسول_كونتينير` | `construct.core.LazyContainer` | دالة |
| `كونستركت_كور_كسول_كونتينير_عناصر` | `construct.core.LazyContainer.items` | دالة |
| `كونستركت_كور_كسول_كونتينير_قيم` | `construct.core.LazyContainer.values` | دالة |
| `كونستركت_كور_كسول_كونتينير_مفاتيح` | `construct.core.LazyContainer.keys` | دالة |
| `كونستركت_كور_كسي_جين` | `construct.core.KsyGen` | دالة |
| `كونستركت_كور_كسي_جين_الوكات_يد` | `construct.core.KsyGen.allocateId` | دالة |
| `كونستركت_كور_كود_جين` | `construct.core.CodeGen` | دالة |
| `كونستركت_كور_كود_جين_ألحق` | `construct.core.CodeGen.append` | دالة |
| `كونستركت_كور_كود_جين_إلى_نص` | `construct.core.CodeGen.toString` | دالة |
| `كونستركت_كور_كود_جين_الوكات_يد` | `construct.core.CodeGen.allocateId` | دالة |
| `كونستركت_كور_كومبريسيد` | `construct.core.Compressed` | دالة |
| `كونستركت_كور_كومبريسيد_LZ_4` | `construct.core.CompressedLZ4` | دالة |
| `كونستركت_كور_كومبوتيد` | `construct.core.Computed` | دالة |
| `كونستركت_كور_كومبيليد` | `construct.core.Compiled` | دالة |
| `كونستركت_كور_كومبيليد_بينتشمارك` | `construct.core.Compiled.benchmark` | دالة |
| `كونستركت_كور_كومبيليد_كومبيل` | `construct.core.Compiled.compile` | دالة |
| `كونستركت_كور_كونست` | `construct.core.Const` | دالة |
| `كونستركت_كور_كونست_خطأ` | `construct.core.ConstError` | دالة |
| `كونستركت_كور_كونستروكت` | `construct.core.Construct` | دالة |
| `كونستركت_كور_كونستروكت_بارس` | `construct.core.Construct.parse` | دالة |
| `كونستركت_كور_كونستروكت_بارس_تدفق` | `construct.core.Construct.parse_stream` | دالة |
| `كونستركت_كور_كونستروكت_بارس_ملف` | `construct.core.Construct.parse_file` | دالة |
| `كونستركت_كور_كونستروكت_بويلد` | `construct.core.Construct.build` | دالة |
| `كونستركت_كور_كونستروكت_بويلد_تدفق` | `construct.core.Construct.build_stream` | دالة |
| `كونستركت_كور_كونستروكت_بويلد_ملف` | `construct.core.Construct.build_file` | دالة |
| `كونستركت_كور_كونستروكت_بينتشمارك` | `construct.core.Construct.benchmark` | دالة |
| `كونستركت_كور_كونستروكت_خطأ` | `construct.core.ConstructError` | دالة |
| `كونستركت_كور_كونستروكت_سيزيوف` | `construct.core.Construct.sizeof` | دالة |
| `كونستركت_كور_كونستروكت_كومبيل` | `construct.core.Construct.compile` | دالة |
| `كونستركت_كور_كونستروكت_يكسبورت_كسي` | `construct.core.Construct.export_ksy` | دالة |
| `كونستركت_كور_لاشيء_من` | `construct.core.NoneOf` | دالة |
| `كونستركت_كور_مابينج` | `construct.core.Mapping` | دالة |
| `كونستركت_كور_مابينج_خطأ` | `construct.core.MappingError` | دالة |
| `كونستركت_كور_متماثل_ادابتير` | `construct.core.SymmetricAdapter` | دالة |
| `كونستركت_كور_مدى_خطأ` | `construct.core.RangeError` | دالة |
| `كونستركت_كور_ناميد_صف` | `construct.core.NamedTuple` | دالة |
| `كونستركت_كور_ناميد_صف_خطأ` | `construct.core.NamedTupleError` | دالة |
| `كونستركت_كور_نص_خطأ` | `construct.core.StringError` | دالة |
| `كونستركت_كور_نص_ينكوديد` | `construct.core.StringEncoded` | دالة |
| `كونستركت_كور_نول_تيرميناتيد` | `construct.core.NullTerminated` | دالة |
| `كونستركت_كور_نول_ستريبيد` | `construct.core.NullStripped` | دالة |
| `كونستركت_كور_هيفيناتيديكت` | `construct.core.hyphenatedict` | دالة |
| `كونستركت_كور_هيفيناتيليست` | `construct.core.hyphenatelist` | دالة |
| `كونستركت_كور_هيكس` | `construct.core.Hex` | دالة |
| `كونستركت_كور_هيكس_فرّغ` | `construct.core.HexDump` | دالة |
| `كونستركت_كور_واحد_من` | `construct.core.OneOf` | دالة |
| `كونستركت_كور_وبتيونال` | `construct.core.Optional` | دالة |
| `كونستركت_كور_وفسيتيد_نهاية` | `construct.core.OffsettedEnd` | دالة |
| `كونستركت_كور_يف` | `construct.core.If` | دالة |
| `كونستركت_كور_يف_ثين_يلس` | `construct.core.IfThenElse` | دالة |
| `كونستركت_كور_يفالوات` | `construct.core.evaluate` | دالة |
| `كونستركت_كور_يكسبر_ادابتير` | `construct.core.ExprAdapter` | دالة |
| `كونستركت_كور_يكسبر_فاليداتور` | `construct.core.ExprValidator` | دالة |
| `كونستركت_كور_يكسبر_متماثل_ادابتير` | `construct.core.ExprSymmetricAdapter` | دالة |
| `كونستركت_كور_يكسبليسيت_خطأ` | `construct.core.ExplicitError` | دالة |
| `كونستركت_كور_يكستراكتفيلد` | `construct.core.extractfield` | دالة |
| `كونستركت_كور_ينتيجير_خطأ` | `construct.core.IntegerError` | دالة |
| `كونستركت_كور_ينديكسينج` | `construct.core.Indexing` | دالة |
| `كونستركت_كور_ينكريبتيد_سيم` | `construct.core.EncryptedSym` | دالة |
| `كونستركت_كور_ينكريبتيد_سيم_ايد` | `construct.core.EncryptedSymAead` | دالة |
| `كونستركت_كور_ينكودينجونيت` | `construct.core.encodingunit` | دالة |
| `كونستركت_كور_ينوم` | `construct.core.Enum` | دالة |
| `كونستركت_كور_ينوم_ينتيجير` | `construct.core.EnumInteger` | دالة |
| `كونستركت_كور_ينوم_ينتيجير_نص` | `construct.core.EnumIntegerString` | دالة |
| `كونستركت_كور_ينوم_ينتيجير_نص_جديد` | `construct.core.EnumIntegerString.new` | دالة |
| `كونستركت_ليب_بي_3_كومبات_بايتات_2_نص` | `construct.lib.py3compat.bytes2str` | دالة |
| `كونستركت_ليب_بي_3_كومبات_بايتات_2_ينتيجيرس` | `construct.lib.py3compat.bytes2integers` | دالة |
| `كونستركت_ليب_بي_3_كومبات_بيت_2_صحيح` | `construct.lib.py3compat.byte2int` | دالة |
| `كونستركت_ليب_بي_3_كومبات_تريمسترينج` | `construct.lib.py3compat.trimstring` | دالة |
| `كونستركت_ليب_بي_3_كومبات_ريبرسترينج` | `construct.lib.py3compat.reprstring` | دالة |
| `كونستركت_ليب_بي_3_كومبات_صحيح_2_بيت` | `construct.lib.py3compat.int2byte` | دالة |
| `كونستركت_ليب_بي_3_كومبات_نص_2_بايتات` | `construct.lib.py3compat.str2bytes` | دالة |
| `كونستركت_ليب_بي_3_كومبات_ينتيجيرس_2_بايتات` | `construct.lib.py3compat.integers2bytes` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO` | `construct.lib.bitstream.RebufferedBytesIO` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_ابحث` | `construct.lib.bitstream.RebufferedBytesIO.seek` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_اقرأ` | `construct.lib.bitstream.RebufferedBytesIO.read` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_اكتب` | `construct.lib.bitstream.RebufferedBytesIO.write` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_تيل` | `construct.lib.bitstream.RebufferedBytesIO.tell` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_تيلابل` | `construct.lib.bitstream.RebufferedBytesIO.tellable` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_سيكابل` | `construct.lib.bitstream.RebufferedBytesIO.seekable` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_كاتشيدتو` | `construct.lib.bitstream.RebufferedBytesIO.cachedto` | دالة |
| `كونستركت_ليب_بيتستريم_ريبوفيريد_بايتات_IO_كاتشيدفروم` | `construct.lib.bitstream.RebufferedBytesIO.cachedfrom` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO` | `construct.lib.bitstream.RestreamedBytesIO` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_أغلق` | `construct.lib.bitstream.RestreamedBytesIO.close` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_ابحث` | `construct.lib.bitstream.RestreamedBytesIO.seek` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_اقرأ` | `construct.lib.bitstream.RestreamedBytesIO.read` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_اكتب` | `construct.lib.bitstream.RestreamedBytesIO.write` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_تيل` | `construct.lib.bitstream.RestreamedBytesIO.tell` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_تيلابل` | `construct.lib.bitstream.RestreamedBytesIO.tellable` | دالة |
| `كونستركت_ليب_بيتستريم_ريستريميد_بايتات_IO_سيكابل` | `construct.lib.bitstream.RestreamedBytesIO.seekable` | دالة |
| `كونستركت_ليب_بيناري_بايتات_2_بيتس` | `construct.lib.binary.bytes2bits` | دالة |
| `كونستركت_ليب_بيناري_بايتات_2_ينتيجير` | `construct.lib.binary.bytes2integer` | دالة |
| `كونستركت_ليب_بيناري_بيتس_2_بايتات` | `construct.lib.binary.bits2bytes` | دالة |
| `كونستركت_ليب_بيناري_بيتس_2_ينتيجير` | `construct.lib.binary.bits2integer` | دالة |
| `كونستركت_ليب_بيناري_سوابيتسينبيتيس` | `construct.lib.binary.swapbitsinbytes` | دالة |
| `كونستركت_ليب_بيناري_سوابيتيس` | `construct.lib.binary.swapbytes` | دالة |
| `كونستركت_ليب_بيناري_سوابيتيسينبيتس` | `construct.lib.binary.swapbytesinbits` | دالة |
| `كونستركت_ليب_بيناري_هيكسليفي` | `construct.lib.binary.hexlify` | دالة |
| `كونستركت_ليب_بيناري_ونهيكسليفي` | `construct.lib.binary.unhexlify` | دالة |
| `كونستركت_ليب_بيناري_ينتيجير_2_بايتات` | `construct.lib.binary.integer2bytes` | دالة |
| `كونستركت_ليب_بيناري_ينتيجير_2_بيتس` | `construct.lib.binary.integer2bits` | دالة |
| `كونستركت_ليب_كونتينيرس_ريكورسيون_قفل` | `construct.lib.containers.recursion_lock` | دالة |
| `كونستركت_ليب_كونتينيرس_ضبط_جلوبال_برينت_بريفات_ينتريس` | `construct.lib.containers.setGlobalPrintPrivateEntries` | دالة |
| `كونستركت_ليب_كونتينيرس_ضبط_جلوبال_برينت_خطأ_أعلام` | `construct.lib.containers.setGlobalPrintFalseFlags` | دالة |
| `كونستركت_ليب_كونتينيرس_ضبط_جلوبال_برينت_فول_سترينجس` | `construct.lib.containers.setGlobalPrintFullStrings` | دالة |
| `كونستركت_ليب_كونتينيرس_قائمة_كونتينير` | `construct.lib.containers.ListContainer` | دالة |
| `كونستركت_ليب_كونتينيرس_قائمة_كونتينير_سيرتش` | `construct.lib.containers.ListContainer.search` | دالة |
| `كونستركت_ليب_كونتينيرس_قائمة_كونتينير_سيرتش_كل` | `construct.lib.containers.ListContainer.search_all` | دالة |
| `كونستركت_ليب_كونتينيرس_كونتينير` | `construct.lib.containers.Container` | دالة |
| `كونستركت_ليب_كونتينيرس_كونتينير_انسخ` | `construct.lib.containers.Container.copy` | دالة |
| `كونستركت_ليب_كونتينيرس_كونتينير_حدّث` | `construct.lib.containers.Container.update` | دالة |
| `كونستركت_ليب_كونتينيرس_كونتينير_سيرتش` | `construct.lib.containers.Container.search` | دالة |
| `كونستركت_ليب_كونتينيرس_كونتينير_سيرتش_كل` | `construct.lib.containers.Container.search_all` | دالة |
| `كونستركت_ليب_هيكس_هيكس_ديسبليد_بايتات` | `construct.lib.hex.HexDisplayedBytes` | دالة |
| `كونستركت_ليب_هيكس_هيكس_ديسبليد_قاموس` | `construct.lib.hex.HexDisplayedDict` | دالة |
| `كونستركت_ليب_هيكس_هيكس_ديسبليد_ينتيجير` | `construct.lib.hex.HexDisplayedInteger` | دالة |
| `كونستركت_ليب_هيكس_هيكس_ديسبليد_ينتيجير_جديد` | `construct.lib.hex.HexDisplayedInteger.new` | دالة |
| `كونستركت_ليب_هيكس_هيكس_فرّغ_ديسبليد_بايتات` | `construct.lib.hex.HexDumpDisplayedBytes` | دالة |
| `كونستركت_ليب_هيكس_هيكس_فرّغ_ديسبليد_قاموس` | `construct.lib.hex.HexDumpDisplayedDict` | دالة |
| `كونستركت_ليب_هيكس_هيكسدومب` | `construct.lib.hex.hexdump` | دالة |
| `كونستركت_ليب_هيكس_هيكسوندومب` | `construct.lib.hex.hexundump` | دالة |
| `كونستركت_يكسبر_بين_يكسبر` | `construct.expr.BinExpr` | دالة |
| `كونستركت_يكسبر_فونك_مسار` | `construct.expr.FuncPath` | دالة |
| `كونستركت_يكسبر_مسار` | `construct.expr.Path` | دالة |
| `كونستركت_يكسبر_مسار_2` | `construct.expr.Path2` | دالة |
| `كونستركت_يكسبر_وني_يكسبر` | `construct.expr.UniExpr` | دالة |
| `كونستركت_يكسبر_يكسبر_ميكسين` | `construct.expr.ExprMixin` | دالة |
| `كونستركت_PY2` | `construct.PY2` | ثابت |
| `كونستركت_PY3` | `construct.PY3` | ثابت |
| `كونستركت_PYPY` | `construct.PYPY` | ثابت |
| `كونستركت_ديبوج_PY2` | `construct.debug.PY2` | ثابت |
| `كونستركت_ديبوج_PY3` | `construct.debug.PY3` | ثابت |
| `كونستركت_ديبوج_PYPY` | `construct.debug.PYPY` | ثابت |
| `كونستركت_ديبوج_ونويندوس` | `construct.debug.ONWINDOWS` | ثابت |
| `كونستركت_كور_PY2` | `construct.core.PY2` | ثابت |
| `كونستركت_كور_PY3` | `construct.core.PY3` | ثابت |
| `كونستركت_كور_PYPY` | `construct.core.PYPY` | ثابت |
| `كونستركت_كور_ونويندوس` | `construct.core.ONWINDOWS` | ثابت |
| `كونستركت_ليب_PY2` | `construct.lib.PY2` | ثابت |
| `كونستركت_ليب_PY3` | `construct.lib.PY3` | ثابت |
| `كونستركت_ليب_PYPY` | `construct.lib.PYPY` | ثابت |
| `كونستركت_ليب_بي_3_كومبات_PY2` | `construct.lib.py3compat.PY2` | ثابت |
| `كونستركت_ليب_بي_3_كومبات_PY3` | `construct.lib.py3compat.PY3` | ثابت |
| `كونستركت_ليب_بي_3_كومبات_PYPY` | `construct.lib.py3compat.PYPY` | ثابت |
| `كونستركت_ليب_بي_3_كومبات_ونويندوس` | `construct.lib.py3compat.ONWINDOWS` | ثابت |
| `كونستركت_ليب_بيناري_PY2` | `construct.lib.binary.PY2` | ثابت |
| `كونستركت_ليب_بيناري_PY3` | `construct.lib.binary.PY3` | ثابت |
| `كونستركت_ليب_بيناري_PYPY` | `construct.lib.binary.PYPY` | ثابت |
| `كونستركت_ليب_بيناري_ونويندوس` | `construct.lib.binary.ONWINDOWS` | ثابت |
| `كونستركت_ليب_كونتينيرس_PY2` | `construct.lib.containers.PY2` | ثابت |
| `كونستركت_ليب_كونتينيرس_PY3` | `construct.lib.containers.PY3` | ثابت |
| `كونستركت_ليب_كونتينيرس_PYPY` | `construct.lib.containers.PYPY` | ثابت |
| `كونستركت_ليب_كونتينيرس_ونويندوس` | `construct.lib.containers.ONWINDOWS` | ثابت |
| `كونستركت_ليب_هيكس_PY2` | `construct.lib.hex.PY2` | ثابت |
| `كونستركت_ليب_هيكس_PY3` | `construct.lib.hex.PY3` | ثابت |
| `كونستركت_ليب_هيكس_PYPY` | `construct.lib.hex.PYPY` | ثابت |
| `كونستركت_ليب_هيكس_ونويندوس` | `construct.lib.hex.ONWINDOWS` | ثابت |
| `كونستركت_ليب_ونويندوس` | `construct.lib.ONWINDOWS` | ثابت |
| `كونستركت_ونويندوس` | `construct.ONWINDOWS` | ثابت |
