# 浏览器操作参考（BJUT 评教）

以下代码在 Exec 中配合浏览器工具使用，仅作参考骨架。每门课表单会重建，必须每门重新 snapshot。

## 基础工具函数

```js
async function snapText(args) {
  const s = await tools.browser_snapshot(args);
  return s?.content?.[0]?.text || "";
}
function refOf(text, needle, nth = 0) {
  const lines = text.split("\n").filter(l => l.includes(needle) && /\[e\d+\]/.test(l));
  const line = lines[nth];
  if (!line) return null;
  const m = line.match(/\[(e\d+)\]/);
  return m ? m[1] : null;
}
async function dismissModal() {
  const m = await tools.browser_evaluate({
    script: "(()=>{const m=document.querySelector('.bootbox.modal');return m?(m.innerText||'').replace(/\\s+/g,' ').slice(0,80):'';})()"
  });
  const txt = m?.content?.[0]?.text || "";
  if (txt) { await tools.browser_press_key({ key: "Escape" }); }
  return txt;
}
```

## 读优配额

```js
const r = await tools.browser_evaluate({
  script: "(()=>{const t=document.body.innerText||'';const m=t.match(/优】不得超过\\s*(\\d+)\\s*门/);return m?Number(m[1]):null;})()"
});
```

## 盘点课程（按表头定位列，避免写死列号）

```js
const inv = await tools.browser_evaluate({
  script: `(()=>{
    const grid=document.querySelector('#gbox_tempGrid') || document.querySelector('table');
    if(!grid) return {err:'grid not found'};
    const heads=[...grid.querySelectorAll('tr th, tr.ui-jqgrid-labels th')].map(th=>(th.innerText||'').trim());
    const idx=n=>heads.findIndex(h=>h===n);
    const rows=[...grid.querySelectorAll('tr.jqgrow')];
    return {heads, rows: rows.map(r=>({
      id:r.id,
      status:(r.cells[idx('状态')]?.innerText||'').trim(),
      teacher:(r.cells[idx('教师')]?.innerText||'').trim(),
      course:(r.cells[idx('课程')]?.innerText||'').trim(),
      klass:(r.cells[idx('教学班')]?.innerText||'').trim()
    }))};
  })()`
});
```

## 单门课填写与校验

```js
async function fillOne(teacher, rating, q1, q2) {
  await dismissModal();
  const gt = await snapText({ selector: "#gbox_tempGrid", compact: true });
  const rowRef = refOf(gt, `cell "${teacher}"`);
  if (!rowRef) return { teacher, err: "row not found" };
  await tools.browser_click({ ref: rowRef });
  await new Promise(r => setTimeout(r, 950));

  const ft = await snapText({ interactive: true, compact: true });
  const rRate = refOf(ft, `button "${rating}"`);
  const hege = ft.split("\n")
    .filter(l => l.includes('button "合格"') && /\[e\d+\]/.test(l))
    .map(l => l.match(/\[(e\d+)\]/)[1]);
  const q1Ref = refOf(ft, "请至少输入5个字");
  const q2Ref = refOf(ft, "请至少输入2个字");
  const saveRef = refOf(ft, 'button "保存"');
  if (!rRate || hege.length < 2 || !q1Ref || !q2Ref || !saveRef) {
    return { teacher, err: "form refs missing" };
  }

  await tools.browser_fill({ ref: q1Ref, value: q1 });
  await tools.browser_fill({ ref: q2Ref, value: q2 });
  await tools.browser_click({ ref: rRate });
  await tools.browser_click({ ref: hege[0] });
  await tools.browser_click({ ref: hege[1] });

  // 保存前回读校验
  const v1 = await tools.browser_get_input_value({ element: "开放题1", ref: q1Ref });
  const v2 = await tools.browser_get_input_value({ element: "开放题2", ref: q2Ref });
  const t1 = v1?.content?.[0]?.text || "";
  const t2 = v2?.content?.[0]?.text || "";
  if (t1.trim() !== q1 || t2.trim() !== q2) return { teacher, err: "text verify failed" };

  // 校验单选状态（总评等级 + 两个合格）
  const st = await tools.browser_evaluate({
    script: "(()=>[...document.querySelectorAll('input[type=radio]:checked')].map(r=>(r.parentElement?.innerText||'').trim()).join(','))()"
  });
  const labels = st?.content?.[0]?.text || "";
  if (!labels.includes(rating) || labels.split("合格").length - 1 < 2) {
    return { teacher, err: "radio verify failed", labels };
  }

  await tools.browser_click({ ref: saveRef });
  await new Promise(r => setTimeout(r, 1100));
  const modal = await dismissModal();
  return { teacher, rating, ok: modal.includes("保存成功"), modal };
}
```

## 注意

- `browser_is_checked` 的 ref 应指向 radio 本身；若快照里按钮与 radio 分离，取 radio 的 ref。
- 优配额被拦截时，把当前课降为「良」重试一次。
- 保存后统计数字不会立即更新，需刷新页面核对总数。
