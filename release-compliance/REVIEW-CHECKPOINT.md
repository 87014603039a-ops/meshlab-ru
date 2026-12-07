# RU6 binary release — review checkpoint, 2026-12-07

Status: NOT cleared for public binary release. Do not publish the draft binary asset yet.

- Original binary build: [run 6](https://github.com/87014603039a-ops/meshlab-ru/actions/runs/47750062137), commit b5e2f68525d070c3aef476a2ee2767effc825115.
- License evidence: [run 7](https://github.com/87014603039a-ops/meshlab-ru/actions/runs/47761706354).
- Source recovery: [run 8](https://github.com/87014603039a-ops/meshlab-ru/actions/runs/47774991816). Source-Materials artifact ID 16039487710, 607379803 bytes, SHA-256 869a6d3bbe8883201730a88e6a824a381305731be2e026be177a2f69a6f991d8. User reports having downloaded it; local checksum not yet confirmed. Temporary artifacts expire 2026-12-21.
- Hardware OpenGL test package was reported working by user. It omits vc_redist.x64.exe, opengl32sw.dll, d3dcompiler_47.dll, libEGL.dll and libGLESv2.dll. No binary release has been authorized.
- Run 8 source notices manifest reports all nine upstream archives downloaded. Exact source correspondence and full source tree still require review.

## Remaining issue: CGAL 5.6 Windows auxiliary GMP/MPFR

The binary hashes match the recovered CGAL auxiliary distribution:
- libgmp-10.dll: fec43cb18ce0ec8a5dd6ad1db745747167310ccb92b5acff0d445a8b3013f009
- libmpfr-4.dll: 09b3b868b96433991fc15c9c5ae6f9a44c62d2e21194110442607917391ed927

Base source versions identified: GMP 5.0.1 and MPFR 3.0.0. CGAL documents distribution of precompiled binaries: https://doc.cgal.org/5.6/Manual/thirdparty.html . The exact Windows build scripts, configuration and patches have not been established. Upstream version archives alone do not prove correspondence.

## Draft question for CGAL maintainers (not submitted)

Where can we obtain the complete corresponding source, including any modifications, configuration and scripts used to build libgmp-10.dll and libmpfr-4.dll shipped in CGAL-5.6-win64-auxiliary-libraries-gmp-mpfr.zip? We are preparing a GPL MeshLab localization distribution and want to provide the correct materials. SHA-256 values above identify the binaries. Thank you.

## Next steps

Verify the downloaded source artifact against the recorded digest; inspect the source tree and nested dependency notices; resolve GMP/MPFR correspondence through upstream evidence or a separately tested build from documented sources. Complete Qt attribution, nested notices and stable corresponding-source hosting before binary release. GPL source-only localization is a separate fallback, not a claim that the portable binary is cleared. See https://www.gnu.org/licenses/gpl-3.0.html section 6.
