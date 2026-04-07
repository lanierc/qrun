# Maintainer: Your Name <your@email.com>
pkgname=qrun-git
_pkgname=qrun
pkgver=1.0.0
pkgrel=1
pkgdesc="A lightweight CLI tool to compile and run C, C++, Python, and Go instantly."
arch=('any')
url="https://github.com/YOUR_USERNAME/qrun"
license=('MIT')
depends=('gcc' 'python' 'go')
makedepends=('git')
source=("git+https://github.com/YOUR_USERNAME/qrun.git")
sha256sums=('SKIP')

package() {
    cd "$srcdir/$_pkgname"
    # Install the script as 'qrun' in /usr/bin
    install -Dm755 qrun.sh "$pkgdir/usr/bin/qrun"
}
