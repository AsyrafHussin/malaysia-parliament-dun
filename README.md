# Malaysia Parliament & DUN

A Comprehensive List of Malaysia Parliament (Parlimen) and State Assembly (DUN) constituencies based on GE15 (PRU-15) 2022, available in JSON format.

## Overview

This repository provides an extensive collection of Malaysia parliamentary and state constituencies, indexed by state. It serves as a useful resource for developers, researchers, and anyone interested in electoral data for Malaysia.

## Data Structure

The data is structured in JSON, and the format is as follows:

```json
{
  "name": "Kelantan",
  "parliament": [
    {
      "code": "P023",
      "name": "Rantau Panjang",
      "dun": [
        {
          "code": "N14",
          "name": "Chetok"
        },
        {
          "code": "N15",
          "name": "Gual Periok"
        },
        {
          "code": "N16",
          "name": "Apam Putra"
        }
      ]
    }
  ]
}
```

> **Note:** Federal Territories (W.P. Kuala Lumpur, W.P. Putrajaya, W.P. Labuan) do not have State Assembly (DUN) seats, so the `dun` field will return an empty array `[]`.

## Statistics

- **Total Parliament seats:** 222
- **Total DUN seats:** 600
- **Based on:** GE15 (PRU-15) 2022

## Table of Contents

- [All Constituencies](all.json)
- [Johor](johor.json)
- [Kedah](kedah.json)
- [Kelantan](kelantan.json)
- [Kuala Lumpur](kuala_lumpur.json)
- [Labuan](labuan.json)
- [Melaka](melaka.json)
- [Negeri Sembilan](negeri_sembilan.json)
- [Pahang](pahang.json)
- [Pulau Pinang](pulau_pinang.json)
- [Perak](perak.json)
- [Perlis](perlis.json)
- [Putrajaya](putrajaya.json)
- [Sabah](sabah.json)
- [Sarawak](sarawak.json)
- [Selangor](selangor.json)
- [Terengganu](terengganu.json)

## What's New

For the latest updates, see the [Changelog](CHANGELOG.md).

- [Initial release with GE15 (PRU-15) 2022 data (2026-03-07)](CHANGELOG.md#2026-03-07)

## NPM

For those interested in installing this dataset via NPM, you can do so with our [malaysia-parliament-dun](https://github.com/AsyrafHussin/npm-malaysia-parliament-dun) package.

## Related

Looking for Malaysia postcode data? Check out [malaysia-postcodes](https://github.com/AsyrafHussin/malaysia-postcodes) — a comprehensive list of Malaysia postcodes with city and state information, available in JSON format.

## Contributing

If you find any inaccuracies, typos, or missing data, we welcome contributions! Please feel free to open an issue or submit a pull request.

## License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
