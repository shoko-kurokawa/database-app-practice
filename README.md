<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## database-app-practice

## 概要

COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。
マイグレーション・シーダー・クエリビルダを使って「商品管理システム」の商品一覧機能を作成しました。

## 使用技術

- PHP 8.2
- Laravel 10.0
- MySQL
- マイグレーション、シーダー

## 学んだこと

- 要件は①マイグレーションを作成・実行②シーダーを作成・実行③コントローラーを作成しクエリビルダーを取得④ルーティングを設定⑤Bladeファイルを配置の順で実装する。
- DBファサードを使用する場合は、use宣言が必須。
- シーダーのTinkerがExitで終了できない場合は、Ctrl+C（またはD）で終了できる。

## 動作確認

以下URLにアクセスし、5件の商品一覧が表示されることを確認する。
http://localhost/products
