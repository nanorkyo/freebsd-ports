PORTNAME=	zstd-jni
DISTVERSIONPREFIX=	v
DISTVERSION=	1.6.0-3
CATEGORIES=	archivers java
MASTER_SITES=	https://repo1.maven.org/maven2/org/jetbrains/annotations/24.1.0/:annotations
DISTFILES+=	annotations-24.1.0.jar:annotations
EXTRACT_ONLY=	${DISTNAME}${EXTRACT_SUFX}

MAINTAINER=	nork@FreeBSD.org
COMMENT=	JNI bindings for Zstd
WWW=		https://github.com/luben/zstd-jni

LICENSE=	BSD2CLAUSE BSD3CLAUSE
LICENSE_COMB=	multi
LICENSE_FILE_BSD2CLAUSE=	${WRKSRC}/LICENSE
LICENSE_FILE_BSD3CLAUSE=	${WRKSRC}/src/main/native/LICENSE

USES=		java:build
USE_GITHUB=	yes
GH_ACCOUNT=	luben
JAVA_VERSION=	25+
USE_LDCONFIG=	yes

PLIST_SUB=	DISTVERSION="${DISTVERSION}"
PORTDOCS=	*

OPTIONS_DEFINE=	DOCS

do-build:
	@${MKDIR} ${WRKDIR}/gensrc/com/github/luben/zstd/util \
		${WRKDIR}/classes/META-INF/versions/22 \
		${WRKDIR}/classes/freebsd/${ARCH}
	@${PRINTF} 'package com.github.luben.zstd.util;\n\npublic class ZstdVersion {\n\tpublic static final String VERSION = "%s";\n}\n' \
		"${DISTVERSION}" \
		> ${WRKDIR}/gensrc/com/github/luben/zstd/util/ZstdVersion.java
	${JAVAC} --release 8 -encoding UTF-8 -Xlint:unchecked \
		-classpath ${DISTDIR}/annotations-24.1.0.jar \
		-d ${WRKDIR}/classes \
		${WRKSRC}/src/main/java/com/github/luben/zstd/*.java \
		${WRKSRC}/src/main/java/com/github/luben/zstd/util/*.java \
		${WRKDIR}/gensrc/com/github/luben/zstd/util/ZstdVersion.java
	${JAVAC} --release 22 -encoding UTF-8 -Xlint:unchecked \
		-classpath ${DISTDIR}/annotations-24.1.0.jar:${WRKDIR}/classes \
		-d ${WRKDIR}/classes/META-INF/versions/22 \
		${WRKSRC}/src/main/java22/com/github/luben/zstd/*.java
	${CC} ${CFLAGS} -fPIC -shared -std=c99 -DZSTD_MULTITHREAD=1 \
		-I${JAVA_HOME}/include -I${JAVA_HOME}/include/freebsd \
		-I${WRKSRC}/src/main/native -I${WRKSRC}/src/main/native/common \
		-Wl,--version-script=${WRKSRC}/libzstd-jni.so.map \
		-Wl,-Bsymbolic -Wl,-z,relro,-z,now -lpthread \
		-o ${WRKDIR}/classes/freebsd/${ARCH}/libzstd-jni-${DISTVERSION}.so \
		${WRKSRC}/src/main/native/*.c \
		${WRKSRC}/src/main/native/common/*.c \
		${WRKSRC}/src/main/native/compress/*.c \
		${WRKSRC}/src/main/native/decompress/*.[cS] \
		${WRKSRC}/src/main/native/dictBuilder/*.c
	${STRIP_CMD} ${WRKDIR}/classes/freebsd/${ARCH}/libzstd-jni-${DISTVERSION}.so
	@${PRINTF} 'Manifest-Version: 1.0\nMulti-Release: true\nAutomatic-Module-Name: com.github.luben.zstd_jni\nBundle-ManifestVersion: 2\nBundle-Name: zstd-jni\nBundle-SymbolicName: com.github.luben.zstd-jni\nBundle-Version: %s\nBundle-Vendor: com.github.luben\nBundle-License: https://opensource.org/licenses/BSD-2-Clause\nExport-Package: com.github.luben.zstd;version="%s",\n com.github.luben.zstd.util;version="%s"\n' \
		"${PORTVERSION}" "${PORTVERSION}" "${PORTVERSION}" \
		> ${WRKDIR}/MANIFEST.MF
	${JAR} cfm ${WRKDIR}/zstd-jni-${DISTVERSION}.jar ${WRKDIR}/MANIFEST.MF \
		-C ${WRKDIR}/classes .

do-build-DOCS-on:
	@${MKDIR} ${WRKDIR}/apidocs
	${JAVADOC} --release 8 -encoding UTF-8 -quiet -Xdoclint:none \
		-classpath ${DISTDIR}/annotations-24.1.0.jar \
		-d ${WRKDIR}/apidocs \
		${WRKSRC}/src/main/java/com/github/luben/zstd/*.java \
		${WRKSRC}/src/main/java/com/github/luben/zstd/util/*.java \
		${WRKDIR}/gensrc/com/github/luben/zstd/util/ZstdVersion.java

do-install:
	@${MKDIR} ${STAGEDIR}${JAVAJARDIR}
	${INSTALL_DATA} ${WRKDIR}/zstd-jni-${DISTVERSION}.jar \
		${STAGEDIR}${JAVAJARDIR}/zstd-jni-${DISTVERSION}.jar
	${LN} -sf zstd-jni-${DISTVERSION}.jar \
		${STAGEDIR}${JAVAJARDIR}/zstd-jni.jar
	${INSTALL_LIB} ${WRKDIR}/classes/freebsd/${ARCH}/libzstd-jni-${DISTVERSION}.so \
		${STAGEDIR}${PREFIX}/lib/libzstd-jni-${DISTVERSION}.so

do-install-DOCS-on:
	@${MKDIR} ${STAGEDIR}${DOCSDIR}
	(cd ${WRKDIR}/apidocs && ${COPYTREE_SHARE} . ${STAGEDIR}${DOCSDIR})

do-test:
	@${MKDIR} ${WRKDIR}/testclasses
	@${PRINTF} 'import com.github.luben.zstd.Zstd;\nimport java.nio.charset.StandardCharsets;\npublic class SmokeTest {\n  public static void main(String[] args) {\n    byte[] src = "Hello zstd-jni on FreeBSD!".repeat(100).getBytes(StandardCharsets.UTF_8);\n    byte[] cmp = Zstd.compress(src);\n    byte[] dec = Zstd.decompress(cmp, src.length);\n    if (!java.util.Arrays.equals(src, dec)) throw new AssertionError("Mismatch");\n    System.out.println("zstd-jni OK: " + src.length + " -> " + cmp.length + " -> " + dec.length);\n  }\n}\n' \
		> ${WRKDIR}/testclasses/SmokeTest.java
	${JAVAC} -classpath ${STAGEDIR}${JAVAJARDIR}/zstd-jni.jar \
		-d ${WRKDIR}/testclasses ${WRKDIR}/testclasses/SmokeTest.java
	${JAVA} -classpath ${WRKDIR}/testclasses:${STAGEDIR}${JAVAJARDIR}/zstd-jni.jar SmokeTest
	${JAVA} -Djdk.util.jar.enableMultiRelease=false \
		-classpath ${WRKDIR}/testclasses:${STAGEDIR}${JAVAJARDIR}/zstd-jni.jar SmokeTest

.include <bsd.port.mk>
