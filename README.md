# مكتبة oslo_db للغة APL

مكتبة oslo_db للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `oslo_db`.

## التثبيت

```
عمار مكتبة تحميل oslo_db
```

أو من داخل مشروعك:

```apl
استورد oslo_db
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `oslo_db`، فلازم تكون متسطبة:

```
pip install oslo.db
```

## الكلمات اللي بتضيفها

**191 عنصراً عربياً** (الدوال: 183، الثوابت: 8).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وسلو_دب_ابي_DBAPI` | `oslo_db.api.DBAPI` | دالة |
| `وسلو_دب_ابي_DBAPI_فروم_إعداد` | `oslo_db.api.DBAPI.from_config` | دالة |
| `وسلو_دب_ابي_إعادة_محاولة_عند_ديدلوك` | `oslo_db.api.retry_on_deadlock` | دالة |
| `وسلو_دب_ابي_إعادة_محاولة_عند_ريكويست` | `oslo_db.api.retry_on_request` | دالة |
| `وسلو_دب_ابي_ساف_فور_دب_إعادة_محاولة` | `oslo_db.api.safe_for_db_retry` | دالة |
| `وسلو_دب_ابي_وراب_دب_إعادة_محاولة` | `oslo_db.api.wrap_db_retry` | دالة |
| `وسلو_دب_استثناء_DB_بيانات_خطأ` | `oslo_db.exception.DBDataError` | دالة |
| `وسلو_دب_استثناء_DB_خطأ` | `oslo_db.exception.DBError` | دالة |
| `وسلو_دب_استثناء_DB_دوبليكات_ينتري` | `oslo_db.exception.DBDuplicateEntry` | دالة |
| `وسلو_دب_استثناء_DB_ديدلوك` | `oslo_db.exception.DBDeadlock` | دالة |
| `وسلو_دب_استثناء_DB_ريفيرينك_خطأ` | `oslo_db.exception.DBReferenceError` | دالة |
| `وسلو_دب_استثناء_DB_كونسترينت_خطأ` | `oslo_db.exception.DBConstraintError` | دالة |
| `وسلو_دب_استثناء_DB_كونسيستينسي_خطأ` | `oslo_db.exception.DBConsistencyError` | دالة |
| `وسلو_دب_استثناء_DB_كونيكتيون_خطأ` | `oslo_db.exception.DBConnectionError` | دالة |
| `وسلو_دب_استثناء_DB_ميجراتيون_خطأ` | `oslo_db.exception.DBMigrationError` | دالة |
| `وسلو_دب_استثناء_DB_نوت_سوبورتيد_خطأ` | `oslo_db.exception.DBNotSupportedError` | دالة |
| `وسلو_دب_استثناء_DB_نون_يكسيستينت_تابل` | `oslo_db.exception.DBNonExistentTable` | دالة |
| `وسلو_دب_استثناء_DB_نون_يكسيستينت_داتاباس` | `oslo_db.exception.DBNonExistentDatabase` | دالة |
| `وسلو_دب_استثناء_DB_نون_يكسيستينت_كونسترينت` | `oslo_db.exception.DBNonExistentConstraint` | دالة |
| `وسلو_دب_استثناء_DB_ينفاليد_ونيكود_باراميتير` | `oslo_db.exception.DBInvalidUnicodeParameter` | دالة |
| `وسلو_دب_استثناء_إعادة_محاولة_ريكويست` | `oslo_db.exception.RetryRequest` | دالة |
| `وسلو_دب_استثناء_باكيند_نوت_افيلابل` | `oslo_db.exception.BackendNotAvailable` | دالة |
| `وسلو_دب_استثناء_كانت_بدء_ينجين_خطأ` | `oslo_db.exception.CantStartEngineError` | دالة |
| `وسلو_دب_استثناء_كولومن_خطأ` | `oslo_db.exception.ColumnError` | دالة |
| `وسلو_دب_استثناء_كونتيكست_نوت_ريكويستيد_خطأ` | `oslo_db.exception.ContextNotRequestedError` | دالة |
| `وسلو_دب_استثناء_نو_ينجين_كونتيكست_يستابليشيد` | `oslo_db.exception.NoEngineContextEstablished` | دالة |
| `وسلو_دب_استثناء_ينفاليد_رتّب_مفتاح` | `oslo_db.exception.InvalidSortKey` | دالة |
| `وسلو_دب_خيارات_ضبط_ديفاولتس` | `oslo_db.options.set_defaults` | دالة |
| `وسلو_دب_خيارات_قائمة_وبتس` | `oslo_db.options.list_opts` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_جسون_ينكوديد_قائمة` | `oslo_db.sqlalchemy.types.JsonEncodedList` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_جسون_ينكوديد_قاموس` | `oslo_db.sqlalchemy.types.JsonEncodedDict` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_جسون_ينكوديد_نوع` | `oslo_db.sqlalchemy.types.JsonEncodedType` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_جسون_ينكوديد_نوع_بروسيس_بيند_بارام` | `oslo_db.sqlalchemy.types.JsonEncodedType.process_bind_param` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_جسون_ينكوديد_نوع_بروسيس_نتيجة_قيمة` | `oslo_db.sqlalchemy.types.JsonEncodedType.process_result_value` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_سوفت_احذف_ينتيجير` | `oslo_db.sqlalchemy.types.SoftDeleteInteger` | دالة |
| `وسلو_دب_سقلالتشيمي_أنواع_سوفت_احذف_ينتيجير_بروسيس_بيند_بارام` | `oslo_db.sqlalchemy.types.SoftDeleteInteger.process_bind_param` | دالة |
| `وسلو_دب_سقلالتشيمي_اسينسيو_فاكاد_اسينك_ترانساكتيون_كونتيكست_بروفيدير` | `oslo_db.sqlalchemy.asyncio_facade.async_transaction_context_provider` | دالة |
| `وسلو_دب_سقلالتشيمي_اسينسيو_فاكاد_ترانساكتيون_كونتيكست` | `oslo_db.sqlalchemy.asyncio_facade.transaction_context` | دالة |
| `وسلو_دب_سقلالتشيمي_اسينسيو_فاكاد_كونفيجور` | `oslo_db.sqlalchemy.asyncio_facade.configure` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند` | `oslo_db.sqlalchemy.provision.Backend` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_أسقط_كل_وبجيكتس` | `oslo_db.sqlalchemy.provision.Backend.drop_all_objects` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_أسقط_ناميد_داتاباس` | `oslo_db.sqlalchemy.provision.Backend.drop_named_database` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_إنشاء_ناميد_داتاباس` | `oslo_db.sqlalchemy.provision.Backend.create_named_database` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_باكيند_فور_داتاباس_نوع` | `oslo_db.sqlalchemy.provision.Backend.backend_for_database_type` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_بروفيسيونيد_داتاباس_ورل` | `oslo_db.sqlalchemy.provision.Backend.provisioned_database_url` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_داتاباس_يكسيستس` | `oslo_db.sqlalchemy.provision.Backend.database_exists` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_ريساورك` | `oslo_db.sqlalchemy.provision.BackendResource` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_ريساورك_كلين` | `oslo_db.sqlalchemy.provision.BackendResource.clean` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_ريساورك_ماك` | `oslo_db.sqlalchemy.provision.BackendResource.make` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_ريساورك_هل_ديرتي` | `oslo_db.sqlalchemy.provision.BackendResource.isDirty` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_كل_فيابل_باكيندس` | `oslo_db.sqlalchemy.provision.Backend.all_viable_backends` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل` | `oslo_db.sqlalchemy.provision.BackendImpl` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_أسقط_اديتيونال_وبجيكتس` | `oslo_db.sqlalchemy.provision.BackendImpl.drop_additional_objects` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_أسقط_كل_وبجيكتس` | `oslo_db.sqlalchemy.provision.BackendImpl.drop_all_objects` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_أسقط_ناميد_داتاباس` | `oslo_db.sqlalchemy.provision.BackendImpl.drop_named_database` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_إنشاء_ناميد_داتاباس` | `oslo_db.sqlalchemy.provision.BackendImpl.create_named_database` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_إنشاء_وبورتونيستيك_دريفير_ورل` | `oslo_db.sqlalchemy.provision.BackendImpl.create_opportunistic_driver_url` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_بروفيسيونيد_داتاباس_ورل` | `oslo_db.sqlalchemy.provision.BackendImpl.provisioned_database_url` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_ديسبوس` | `oslo_db.sqlalchemy.provision.BackendImpl.dispose` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_باكيند_يمبل_كل_يمبلس` | `oslo_db.sqlalchemy.provision.BackendImpl.all_impls` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_بروفيسيونيد_داتاباس` | `oslo_db.sqlalchemy.provision.ProvisionedDatabase` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_داتاباس_ريساورك` | `oslo_db.sqlalchemy.provision.DatabaseResource` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_داتاباس_ريساورك_كلين` | `oslo_db.sqlalchemy.provision.DatabaseResource.clean` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_داتاباس_ريساورك_ماك` | `oslo_db.sqlalchemy.provision.DatabaseResource.make` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_داتاباس_ريساورك_هل_ديرتي` | `oslo_db.sqlalchemy.provision.DatabaseResource.isDirty` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_ستشيما` | `oslo_db.sqlalchemy.provision.Schema` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_ستشيما_ريساورك` | `oslo_db.sqlalchemy.provision.SchemaResource` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_ستشيما_ريساورك_كلين` | `oslo_db.sqlalchemy.provision.SchemaResource.clean` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_ستشيما_ريساورك_ماك` | `oslo_db.sqlalchemy.provision.SchemaResource.make` | دالة |
| `وسلو_دب_سقلالتشيمي_بروفيسيون_ستشيما_ريساورك_هل_ديرتي` | `oslo_db.sqlalchemy.provision.SchemaResource.isDirty` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_أساس_باكيند_سبيسيفيك` | `oslo_db.sqlalchemy.test_base.backend_specific` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_أساس_دب_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.BaseDbFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_أساس_دب_فيكستور_جلب_بير_تيست_ينجينيفاكاد` | `oslo_db.sqlalchemy.test_fixtures.BaseDbFixture.get_per_test_enginefacade` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_أساس_دب_فيكستور_جلب_ينجينيفاكاد` | `oslo_db.sqlalchemy.test_fixtures.BaseDbFixture.get_enginefacade` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_اد_هوك_دب_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.AdHocDbFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_بوستجريسقل_وبورتونيستيك_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.PostgresqlOpportunisticFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_جينيراتيس_ستشيما` | `oslo_db.sqlalchemy.test_fixtures.GeneratesSchema` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_جينيراتيس_ستشيما_جينيرات_ستشيما_إنشاء_كل` | `oslo_db.sqlalchemy.test_fixtures.GeneratesSchema.generate_schema_create_all` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_جينيراتيس_ستشيما_فروم_ميجراتيونس` | `oslo_db.sqlalchemy.test_fixtures.GeneratesSchemaFromMigrations` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_جينيراتيس_ستشيما_فروم_ميجراتيونس_جينيرات_ستشيما_ميجراتيونس` | `oslo_db.sqlalchemy.test_fixtures.GeneratesSchemaFromMigrations.generate_schema_migrations` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ديليتيس_فروم_ستشيما` | `oslo_db.sqlalchemy.test_fixtures.DeletesFromSchema` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ديليتيس_فروم_ستشيما_احذف_فروم_ستشيما` | `oslo_db.sqlalchemy.test_fixtures.DeletesFromSchema.delete_from_schema` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ديليتيس_فروم_ستشيما_ريسيت_ستشيما_بيانات` | `oslo_db.sqlalchemy.test_fixtures.DeletesFromSchema.reset_schema_data` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ريبلاك_ينجين_فاكاد_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.ReplaceEngineFacadeFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ريسيتس_بيانات` | `oslo_db.sqlalchemy.test_fixtures.ResetsData` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ريسيتس_بيانات_ريسيت_ستشيما_بيانات` | `oslo_db.sqlalchemy.test_fixtures.ResetsData.reset_schema_data` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_ريسيتس_بيانات_سيتوب_فور_ريسيت` | `oslo_db.sqlalchemy.test_fixtures.ResetsData.setup_for_reset` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_سيمبل_دب_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.SimpleDbFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_مي_SQL_وبورتونيستيك_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.MySQLOpportunisticFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبتيميز_باكاج_تيست_لودير` | `oslo_db.sqlalchemy.test_fixtures.optimize_package_test_loader` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبتيميز_مودول_تيست_لودير` | `oslo_db.sqlalchemy.test_fixtures.optimize_module_test_loader` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبورتونيستيك_DB_تيست_ميكسين` | `oslo_db.sqlalchemy.test_fixtures.OpportunisticDBTestMixin` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبورتونيستيك_DB_تيست_ميكسين_جينيرات_فيكستوريس` | `oslo_db.sqlalchemy.test_fixtures.OpportunisticDBTestMixin.generate_fixtures` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبورتونيستيك_DB_تيست_ميكسين_ضبط_وب` | `oslo_db.sqlalchemy.test_fixtures.OpportunisticDBTestMixin.setUp` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبورتونيستيك_دب_فيكستور` | `oslo_db.sqlalchemy.test_fixtures.OpportunisticDbFixture` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_تضمين_وبجيكت` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.include_object` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_تيست_موديلس_تزامن` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.test_models_sync` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_جلب_ميتاداتا` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.get_metadata` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_جلب_ينجين` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.get_engine` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_دب_تزامن` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.db_sync` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_صفّي_ميتاداتا_ديف` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.filter_metadata_diff` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_كومبار_سيرفير_افتراضي` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.compare_server_default` | دالة |
| `وسلو_دب_سقلالتشيمي_تيست_ميجراتيونس_موديلس_ميجراتيونس_تزامن_كومبار_نوع` | `oslo_db.sqlalchemy.test_migrations.ModelsMigrationsSync.compare_type` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_حدّث_ريتورنينج_بك` | `oslo_db.sqlalchemy.update_match.update_returning_pk` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_حدّث_عند_طابق` | `oslo_db.sqlalchemy.update_match.update_on_match` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_كانت_حدّث_استثناء` | `oslo_db.sqlalchemy.update_match.CantUpdateException` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_مانوفاكتور_بيرسيستينت_وبجيكت` | `oslo_db.sqlalchemy.update_match.manufacture_persistent_object` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_مانوفاكتور_كريتيريا` | `oslo_db.sqlalchemy.update_match.manufacture_criteria` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_مانوفاكتور_ينتيتي_كريتيريا` | `oslo_db.sqlalchemy.update_match.manufacture_entity_criteria` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_مولتي_روس_ماتشيد` | `oslo_db.sqlalchemy.update_match.MultiRowsMatched` | دالة |
| `وسلو_دب_سقلالتشيمي_حدّث_طابق_نو_روس_ماتشيد` | `oslo_db.sqlalchemy.update_match.NoRowsMatched` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_تيميستامب_ميكسين` | `oslo_db.sqlalchemy.models.TimestampMixin` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_سوفت_احذف_ميكسين` | `oslo_db.sqlalchemy.models.SoftDeleteMixin` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_سوفت_احذف_ميكسين_سوفت_احذف` | `oslo_db.sqlalchemy.models.SoftDeleteMixin.soft_delete` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس` | `oslo_db.sqlalchemy.models.ModelBase` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_جلب` | `oslo_db.sqlalchemy.models.ModelBase.get` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_حدّث` | `oslo_db.sqlalchemy.models.ModelBase.update` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_ساف` | `oslo_db.sqlalchemy.models.ModelBase.save` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_عناصر` | `oslo_db.sqlalchemy.models.ModelBase.items` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_مفاتيح` | `oslo_db.sqlalchemy.models.ModelBase.keys` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_أساس_يتيريتيمس` | `oslo_db.sqlalchemy.models.ModelBase.iteritems` | دالة |
| `وسلو_دب_سقلالتشيمي_موديلس_موديل_مكرر` | `oslo_db.sqlalchemy.models.ModelIterator` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_تشيك_بلوجين_ينابليد` | `oslo_db.sqlalchemy.migration_cli.manager.check_plugin_enabled` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير_دونجراد` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager.downgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير_ريفيسيون` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager.revision` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير_ستامب` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager.stamp` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير_فيرسيون` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager.version` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ماناجير_وبجراد` | `oslo_db.sqlalchemy.migration_cli.manager.MigrationManager.upgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_دونجراد` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.downgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_ريفيسيون` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.revision` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_ستامب` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.stamp` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_فيرسيون` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.version` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_وبجراد` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.upgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_أساس_ميجراتيون_يكستينسيون_أساس_يملك_ريفيسيون` | `oslo_db.sqlalchemy.migration_cli.ext_base.MigrationExtensionBase.has_revision` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_دونجراد` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.downgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_ريفيسيون` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.revision` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_ستامب` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.stamp` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_فيرسيون` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.version` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_وبجراد` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.upgrade` | دالة |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_يكست_اليمبيك_اليمبيك_يكستينسيون_يملك_ريفيسيون` | `oslo_db.sqlalchemy.migration_cli.ext_alembic.AlembicExtension.has_revision` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_أسقط_فهرس` | `oslo_db.sqlalchemy.utils.drop_index` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_أسقط_ولد_دوبليكات_ينتريس_فروم_تابل` | `oslo_db.sqlalchemy.utils.drop_old_duplicate_entries_from_table` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_أضف_فهرس` | `oslo_db.sqlalchemy.utils.add_index` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_إلى_قائمة` | `oslo_db.sqlalchemy.utils.to_list` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_باجينات_كويري` | `oslo_db.sqlalchemy.utils.paginate_query` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_تشانج_فهرس_كولومنس` | `oslo_db.sqlalchemy.utils.change_index_columns` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_تابل` | `oslo_db.sqlalchemy.utils.get_table` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_دب_كونيكتيون_معلومات` | `oslo_db.sqlalchemy.utils.get_db_connection_info` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_فريد_مفاتيح` | `oslo_db.sqlalchemy.utils.get_unique_keys` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_فوريجن_مفتاح_كونسترينت_اسم` | `oslo_db.sqlalchemy.utils.get_foreign_key_constraint_name` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_نون_ينودب_تابليس` | `oslo_db.sqlalchemy.utils.get_non_innodb_tables` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_جلب_ينديكسيس` | `oslo_db.sqlalchemy.utils.get_indexes` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_سينجل_فونكتيون_ديسباتشير` | `oslo_db.sqlalchemy.utils.DialectSingleFunctionDispatcher` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_فونكتيون_ديسباتشير` | `oslo_db.sqlalchemy.utils.DialectFunctionDispatcher` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_فونكتيون_ديسباتشير_ديسباتش_عند_دريفيرنام` | `oslo_db.sqlalchemy.utils.DialectFunctionDispatcher.dispatch_on_drivername` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_فونكتيون_ديسباتشير_ديسباتش_فور` | `oslo_db.sqlalchemy.utils.DialectFunctionDispatcher.dispatch_for` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_فونكتيون_ديسباتشير_ديسباتش_فور_دياليكت` | `oslo_db.sqlalchemy.utils.DialectFunctionDispatcher.dispatch_for_dialect` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_دياليكت_مولتي_فونكتيون_ديسباتشير` | `oslo_db.sqlalchemy.utils.DialectMultiFunctionDispatcher` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_سانيتيز_دب_ورل` | `oslo_db.sqlalchemy.utils.sanitize_db_url` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_فهرس_يكسيستس` | `oslo_db.sqlalchemy.utils.index_exists` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_فهرس_يكسيستس_عند_كولومنس` | `oslo_db.sqlalchemy.utils.index_exists_on_columns` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_كولومن_يكسيستس` | `oslo_db.sqlalchemy.utils.column_exists` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_ماك_ورل` | `oslo_db.sqlalchemy.utils.make_url` | دالة |
| `وسلو_دب_سقلالتشيمي_وتيلس_موديل_كويري` | `oslo_db.sqlalchemy.utils.model_query` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_جلب_ماكير` | `oslo_db.sqlalchemy.orm.get_maker` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_سيسيون` | `oslo_db.sqlalchemy.orm.Session` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_كويري` | `oslo_db.sqlalchemy.orm.Query` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_كويري_حدّث_ريتورنينج_بك` | `oslo_db.sqlalchemy.orm.Query.update_returning_pk` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_كويري_حدّث_عند_طابق` | `oslo_db.sqlalchemy.orm.Query.update_on_match` | دالة |
| `وسلو_دب_سقلالتشيمي_ورم_كويري_سوفت_احذف` | `oslo_db.sqlalchemy.orm.Query.soft_delete` | دالة |
| `وسلو_دب_سقلالتشيمي_يكسك_فيلتيرس_ريجيستير_ينجين` | `oslo_db.sqlalchemy.exc_filters.register_engine` | دالة |
| `وسلو_دب_سقلالتشيمي_يكسك_فيلتيرس_فيلتيرس` | `oslo_db.sqlalchemy.exc_filters.filters` | دالة |
| `وسلو_دب_سقلالتشيمي_يكسك_فيلتيرس_هاندلير` | `oslo_db.sqlalchemy.exc_filters.handler` | دالة |
| `وسلو_دب_سقلالتشيمي_ينجينيس_إنشاء_ينجين` | `oslo_db.sqlalchemy.engines.create_engine` | دالة |
| `وسلو_دب_سقلالتشيمي_ينجينيفاكاد_الريدي_ستارتيد_خطأ` | `oslo_db.sqlalchemy.enginefacade.AlreadyStartedError` | دالة |
| `وسلو_دب_سقلالتشيمي_ينجينيفاكاد_ترانساكتيون_كونتيكست` | `oslo_db.sqlalchemy.enginefacade.transaction_context` | دالة |
| `وسلو_دب_سقلالتشيمي_ينجينيفاكاد_ترانساكتيون_كونتيكست_بروفيدير` | `oslo_db.sqlalchemy.enginefacade.transaction_context_provider` | دالة |
| `وسلو_دب_سقلالتشيمي_ينجينيفاكاد_كونفيجور` | `oslo_db.sqlalchemy.enginefacade.configure` | دالة |
| `وسلو_دب_وارنينج_نوت_سوبورتيد_وارنينج` | `oslo_db.warning.NotSupportedWarning` | دالة |
| `وسلو_دب_سقلالتشيمي_اسينسيو_فاكاد_TYPE_تشيكينج` | `oslo_db.sqlalchemy.asyncio_facade.TYPE_CHECKING` | ثابت |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_أساس_دب_فيكستور_دريفير` | `oslo_db.sqlalchemy.test_fixtures.BaseDbFixture.DRIVER` | ثابت |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_بوستجريسقل_وبورتونيستيك_فيكستور_دريفير` | `oslo_db.sqlalchemy.test_fixtures.PostgresqlOpportunisticFixture.DRIVER` | ثابت |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_مي_SQL_وبورتونيستيك_فيكستور_دريفير` | `oslo_db.sqlalchemy.test_fixtures.MySQLOpportunisticFixture.DRIVER` | ثابت |
| `وسلو_دب_سقلالتشيمي_تيست_فيكستوريس_وبورتونيستيك_DB_تيست_ميكسين_SKIP_ON_ونافيلابل_DB` | `oslo_db.sqlalchemy.test_fixtures.OpportunisticDBTestMixin.SKIP_ON_UNAVAILABLE_DB` | ثابت |
| `وسلو_دب_سقلالتشيمي_ميجراتيون_كلي_ماناجير_ميجراتيون_ناميسباك` | `oslo_db.sqlalchemy.migration_cli.manager.MIGRATION_NAMESPACE` | ثابت |
| `وسلو_دب_سقلالتشيمي_يكسك_فيلتيرس_رولباك_CAUSE_KEY` | `oslo_db.sqlalchemy.exc_filters.ROLLBACK_CAUSE_KEY` | ثابت |
| `وسلو_دب_سقلالتشيمي_ينجينيفاكاد_TYPE_تشيكينج` | `oslo_db.sqlalchemy.enginefacade.TYPE_CHECKING` | ثابت |
