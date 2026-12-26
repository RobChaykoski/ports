PORTNAME=	newt
DISTVERSIONPREFIX=	v
DISTVERSION=	1.22.2
PORTREVISION=	1
CATEGORIES=	net

MAINTAINER=	RobChaykoski@users.noreply.github.com
COMMENT=	Tunneled network connector for Pangolin
WWW=		https://github.com/fosrl/newt

LICENSE=	AGPLv3
LICENSE_FILE=	${WRKSRC}/LICENSE

ONLY_FOR_ARCHS=	amd64
ONLY_FOR_ARCHS_REASON=	newtPlatform is passed at build time per architecture

RUN_DEPENDS=	ca_root_nss>=0:security/ca_root_nss

USES=		go:1.26+,modules
USE_RC_SUBR=	newt

GO_MODULE=	github.com/fosrl/newt
GO_TARGET=	.:${PORTNAME}
GO_BUILDFLAGS=	-ldflags "-s -w -X main.newtVersion=${DISTVERSION} -X main.newtPlatform=freebsd_amd64"

PLIST_FILES=	bin/${PORTNAME}

.include <bsd.port.mk>
