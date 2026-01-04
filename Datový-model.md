# Use Case
Aktuální Use Case je principálně velmi jednoduchý. Systém spustí backend, který načítá veškerá potřebná data z JSON souborů a připraví jednotlivé servisy.
Vše se nyní odehrává na úrovni backendu, kde v rámci konzolových vstupů actor interreaguje s možnostmi nabídky, které mu systém nabízí.
Systém vždy po zvolení nabídky vypíše změny a další možné akce.

# Doménový model
Datový model projektu je JMPS (modulární monolit) ze začátku pouze v Javě (21).
Projekt je dělen na 5 modulů, které spadají pod parent adresář:
imperialSettlers
|-> backend
|-> common
|-> game-core
|-> frontend
|-> frontend-launcher

Přičemž každý modul má své vlastní pomko (včetně root adresáře).
Lehký přehled významu jednotlivých modulů:

## Backend
Klasická springová aplikace, která zajišťuje veškerá data, herní logiku a herní flow v průběhu hry.
Základní význam na backendu mají tyto balíčky a třída:
* engine - zde se zajišťuje veškerá technická logika. Management všech bean, mapování, načítání dat atd.
* config - jedná se o jednoduché konfigurační třídy, které pouze a jenom nastavují potřebné beany
* data - zde jsou třídy, které jakkoliv načítají/ukládají data (především z JSON souborů).
* Manager - třída, která pouze a jenom spouští Spring (takže díky tomu celý backend)

## Common
Veškerá DTO a jejich datové typy jsou v tomto modulu. Proto tento modul nepotřebuje ani unitové testy ani pipelinu, protože se jedná v podstatě o přepravky, které se naplní a někam pošlou. Důvod, proč je to v samostatném modulu a ne na backendu je ten, že díky tomu mohou mít nezávisle na sobě k těmto datům přístup jak frontend, tak backend. Backend to namapuje a frontend použije. Takový je hlavní scénář. A díky tomuto oddělení od sebe není potřeba, aby frontend znal enumerace z backendu.

## Game-core
V tomto modulu bude čistá Java bez jakéhokoliv frameworku. V podstatě se bude jednat o jednoduché třídy, které se budou provolávat a budou v sobě uchovávat herní (business) logiku, jako jsou varianty hráčů, možné akce, tahy, a různá pravidla.

## Frontend
V tomto modulu budou veškeré designové prvky hry. Zde se budou i přímo fyzicky nacházet všechny potřebné obrázky. Tento modul NESMÍ OBSAHOVAT ŽÁDNOU HERNÍ LOGIKU! Na vše se bude dotazovat backendu prostřednictvím servis. Jediná logika, která se zde bude vyskytovat, bude animační případně obsluha FX komponent. Veškeré vyhodnocování a výsledky bude posílat frontend na backend a na základě toho bude dostávat zpětnou vazbu.
V tomto modulu čekáme jako jediném (v pozdější fázi) interakci s actorem.

## Frontend-launcher
Modul, který nemá za úkol nic jiného, než spustit frotnend. Bohužel díky tomu, že frontend používá vlastní module-info (čili to tedy znamená, že je pojmenovaným modulem), tak jej sice může spustit IDEčko, ale nespustí se v operačním systému, protože pojmenovaný modul není registrovaný v javě na class-path. Díky tomuto modulu můžeme tenhle problém obejít, protože spouštíme modul, který provolá jiný a tím pádem je na class-path tento modul a javě už je pak jedno, jestli provolává nějaký další pojmenovaný modul.