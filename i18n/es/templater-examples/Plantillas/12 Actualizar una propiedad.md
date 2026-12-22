<%*
const file = tp.file.find_tfile(tp.file.path(true));
tp.hooks.on_all_templates_executed(async () => {
  await app.fileManager.processFrontMatter(file, fm => {
    fm.reviewed = tp.date.now("YYYY-MM-DD");
    fm.reviews = (fm.reviews ?? 0) + 1;
  });
});
-%>
