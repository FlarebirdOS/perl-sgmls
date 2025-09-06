pkgname=perl-sgmls
pkgver=1.1
pkgrel=1
pkgdesc="A Post-Processor for SGMLS and NSGMLS"
arch=('x86_64')
url="https://search.cpan.org/dist/SGMLSpm"
license=(
    'GPL-2.0-or-later'
    'PerlArtistic'
)
depends=('perl')
options=('!emptydirs')
source=(https://cpan.metacpan.org/authors/id/R/RA/RAAB/SGMLSpm-${pkgver}.tar.gz)
sha256sums=(550c9245291c8df2242f7e88f7921a0f636c7eec92c644418e7d89cfea70b2bd)

prepare() {
    cd SGMLSpm-${pkgver}

    find . -type f -exec chmod 0644 {} \;
}

build() {
    cd SGMLSpm-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd SGMLSpm-${pkgver}

    make DESTDIR=${pkgdir} install
}

