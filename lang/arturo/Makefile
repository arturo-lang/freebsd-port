PORTNAME=	arturo
DISTVERSION=	0.11.0
CATEGORIES=	lang
MASTER_SITES=	https://arturo-lang.io/files/
DISTNAME=	${PORTNAME}-${DISTVERSION}-freebsd-${ARCH:S/aarch64/arm64/}

MAINTAINER=	yaniszaf@gmail.com
COMMENT=	Simple, expressive & portable programming language
WWW=		https://arturo-lang.io/

LICENSE=	MIT

ONLY_FOR_ARCHS=	aarch64 amd64

USES=		zip

NO_BUILD=	yes
NO_WRKSUBDIR=	yes

PLIST_FILES=	bin/arturo

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/arturo ${STAGEDIR}${PREFIX}/bin/

.include <bsd.port.mk>
