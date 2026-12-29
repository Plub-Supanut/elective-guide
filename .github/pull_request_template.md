# Pull Request

## Summary

<!-- อธิบายสั้น ๆ ว่า PR นี้เปลี่ยนอะไร และเพราะอะไร -->

## Type of change

- [ ] ข้อมูลผิด/เพิ่มข้อมูล (`fix:` / `data:`)
- [ ] หน้าเว็บ / UI (`feat:`)
- [ ] เอกสาร / release notes (`docs:`)
- [ ] CI / tooling (`ci:` / `chore:`)

## Checklist

- [ ] `node tools/build-shell.mjs --check` ผ่าน (ไม่ได้แก้ shell ค้าง)
- [ ] `node tools/audit-data.mjs --check` ผ่าน (ตัวเลข/ลิงก์ในเว็บตรงกับ data)
- [ ] ตรวจหน้าเว็บ desktop + mobile แล้ว
- [ ] อัปเดต `CHANGELOG.md` และ `docs/releases/vX.Y.Z.md` ถ้าเป็น release
- [ ] ไม่มี secret หรือข้อมูลส่วนบุคคลใน diff
- [ ] ไม่ได้แก้ส่วน `SSC:AUTO` ด้วยมือ (ให้ `sync-ssc.mjs` จัดการ)

## Related issues

<!-- เช่น Closes #12 -->

## Notes for reviewers
