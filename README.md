# XamDateTimeEditor 特定日付の文字色/背景色を設定する。

XamDateTimeEditor のカレンダーで、特定の日付と土曜、日曜の背景色と文字色を変えるサンプルです。
カレンダーの日付は `CalendarDay` コントロールで表示されるため、`CalendarDay` を対象にした `Style` で `Background` と `Foreground` を設定し、値はコンバーターで決めています。
特定の日付は、コンバーターの `ConverterParameter` にカンマ区切りで渡しています。

詳しい解説は、KB 記事「[XamDateTimeEditor 特定日付の文字色/背景色を設定する。](https://kb.jp.infragistics.com/?p=1120)」を参照してください。

## ポイント

- [MainWindow.xaml](Sample/Sample/MainWindow.xaml): `CalendarDay` の `Background` と `Foreground` を、コンバーターにバインドする `Style` を宣言し、`ConverterParameter` に特定の日付を指定しています。
- [HolidayToBackgroundConverter.cs](Sample/Sample/HolidayToBackgroundConverter.cs): 特定の日付、土曜、日曜かどうかを判定して、背景色を返す `IValueConverter` です。
- [HolidayToForegroundConverter.cs](Sample/Sample/HolidayToForegroundConverter.cs): 同じ条件で文字色を返す `IValueConverter` です。
- [MainWindow.xaml.cs](Sample/Sample/MainWindow.xaml.cs): `XamMonthCalendar` の `ExecutedCommand` イベントで、コマンドの実行後に `CalendarDay` の `Background` と `Foreground` のバインディングを更新しています。

## 実行方法

Visual Studio でソリューション `Sample.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.1 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.Editors.v19.1`, `InfragisticsWPF4.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
