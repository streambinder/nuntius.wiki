# Installation

## Package manager

Installation from repositories is only available for Solus-Project users which have enabled [`ashtray`](/doc/ashtray) repository:

```bash
eopkg it -y paperboy
```

## Run latest source code

```bash
git clone https://github.com/streambinder/paperboy.git
cd paperboy
make
make install
```

### Dependencies

Dependencies on which the code base is relying to be provenly working follow:

Name       | Type    | Version
:--------- | :------ | :------
`libgtk-3` | compile | 3.24.16
`libyaml`  | compile | 0.2.2
`libcurl`  | compile | 7.69.1
`xdg-open` | runtime | 1.1.3