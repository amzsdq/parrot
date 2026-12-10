# Parrot rewrite — agent entry point

## 공통 작업 위생 — 사용하면서 정리 (2026-12-11)

모든 작업에 [전역 clean-as-you-go 작업 위생 계약](https://github.com/amzsdq/PCBridge/blob/main/docs/LOCAL_FOOTPRINT_CONTRACT.md#전역-작업-위생--사용-중에도-정리-2026-12-11)을 적용한다. 정리는 작업과 동시에 수행하는 필수 완료 조건이다. 자신이 만든 임시 파일·폴더·다운로드·테스트 산출물·창/탭·프로세스·임시 연결/예약을 최소화하고, 필요가 끝난 단계에서 즉시 안전하게 정리한다. 결과·Git 원본·복구 가능성·참조 확인이 먼저이며, 사용자/다른 작업의 자료와 활성 상태, 필요한 복구본은 보존한다. 브라우저는 정확한 작업용 탭/창만 정상 닫고 부재를 재조회한다. 실패·중단·인계 시에도 실제 정리 상태와 보존/잔여 이유를 기록한다. 권한/STOP/포커스/보호 경로는 유지하며 무차별 삭제·영구 삭제·일괄 프로세스 종료를 하지 않는다. 소스에 남긴 기록과 실제 정리 완료를 구분한다.

## Mandatory objective-vs-method safety decision protocol (2026-11-07)

**Execution priority:** Read the [shared corrective-method protocol](https://github.com/amzsdq/PCBridge/blob/main/docs/SAFE_TOOL_FAILURE_RECOVERY.md). When an operation fails, diagnose that specific adapter, permission, scope and actual state, keep the authorized goal in view, choose an independently supported implementation, execute it and verify real Chrome installation and authenticated operation. Document observed cause, alternative, receipts and next milestone. Preserve normal STOP, consent and ownership checks during execution.



**Required systems-engineering contract:** Read [Outcome-Driven, Invariant-Based Engineering](https://github.com/amzsdq/PCBridge/blob/main/docs/OUTCOME_DRIVEN_INVARIANT_ENGINEERING_CONTRACT.md) before coding, debugging, release or successor handoff. Map the operator's end-to-end outcome and dependency/authority interfaces; fix the governing primitive, test positive and negative invariants, and verify installed behavior. No single-file/UI symptom fix constitutes completion. This grants no new permission and does not override product-specific STOP/HARDLOCK/release requirements.

## Mandatory deployment pre-read (2026-11-06)

Before **any** candidate build, release-ready publication, browser installation, retry after a safety/tool error, permission request, or handoff, read the [PCBridge cross-workstream deployment method router](https://github.com/amzsdq/PCBridge/blob/main/docs/DEPLOYMENT_METHOD_ROUTER.md), this repository's [release/runbook](docs/RELEASE_PROCESS.md), [README](README.md), and [live smoke checklist](docs/LIVE_SMOKE_CHECKLIST.md). The separate `amzsdq/PCB-Parrot` M7/M8 Native updater is NOT the same product/version/install. This repository's M6/M7 source and `.ready` artifacts are not a deployed Chrome extension; require real authenticated browser load proof and owner-safe evidence before claiming release. The release scripts load their source-local runbook via a fail-closed guard; no guard can prove an AI comprehended the file. Diagnose invalid tool method separately from prohibited side effects; use independently approved first-party primitives without bypassing STOP, account security, scoped consent, or host controls. Never fabricate a live ChatGPT ACK.

