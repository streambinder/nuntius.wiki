# Installation

## Package manager

Installation from repositories is only available for Solus-Project users which have enabled [Theca](/doc/theca) repository:

```bash
eopkg it -y nuntius
```

## Run latest source code

```bash
git clone https://github.com/streambinder/nuntius.git
make -C nuntius
make -C nuntius install
```

### Dependencies

Dependencies on which the code base is relying to be provenly working follow:

Name       | Type    | Version
:--------- | :------ | :------
`libgtk-3` | compile | 3.24.16
`libyaml`  | compile | 0.2.2
`libcurl`  | compile | 7.69.1
`xdg-open` | runtime | 1.1.3