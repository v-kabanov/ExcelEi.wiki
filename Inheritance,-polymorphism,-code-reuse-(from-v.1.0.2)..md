When dealing with hierarchies of POCOs there are a few ways to avoid duplicating code.

To reuse POCO base class member's reference (that accepts base class instance) PocoExportConfigurator has 'AddInherited...' methods. They cannot enforce type safety during compilation, but will perform necessary checks at run time during export configuration.

To map members found in descendant classes PocoExportConfigurator has 'AddDescendant...' methods. They ensure that the type is actually descendant of the configurator's target type, but whether actual POCO instances are actually of that type cannot be determined until actual export (after configuration).

There's also a set of 'polymorphic' methods which accept references from both base and descendants types.

Another and perhaps better way to deal with inheritance is using inheritance and generics in import and export configurations as well. The mapping can be encapsulated in generic classes inheriting from TableMappingReader and PocoExportConfigurator and each other, e.g. like this:

        public class PocoBase
        {
            public int Id { get; set; }

            public DateTime DateTime { get; set; }
        }

        public class PocoOne : PocoBase
        {
            public double?[] Values { get; set; }
        }

        public class PocoTwo : PocoOne
        {
            public int IntegerFromPocoTwo { get; set; }
        }

        public class PocoOneBaseReader<T> : TableMappingReader<T>
            where T: PocoOne
        {
            public PocoOneBaseReader()
            {
                Map(o => o.Id);
                Map(o => o.DateTime);
                Map(o => o.Values, "Joined Values", ParseJoinedValues);
            }

            private double?[] ParseJoinedValues(object joinedValue)
            {
                return joinedValue
                    ?.ToString()
                    .Split(',')
                    .Select(Parse)
                    .ToArray();
            }

            private static double? Parse(string value)
            {
                if (string.IsNullOrEmpty(value))
                    return null;

                return double.Parse(value);
            }
        }
        public class PocoOneReader : PocoOneBaseReader<PocoOne>
        {
        }

        public class PocoTwoReader : PocoOneBaseReader<PocoTwo>
        {
            public PocoTwoReader()
            {
                Map(o => o.IntegerFromPocoTwo);
            }
        }

        public class PocoBaseExportConfigurator<T> : PocoExportConfigurator<T>
            where T: PocoBase
        {
            public PocoBaseExportConfigurator(string sheetName, string dataTableName)
                : base(sheetName, dataTableName)
            {
                AddColumn(o => o.Id);
                AddColumn(o => o.DateTime);
            }
        }

        public class PocoOneExportBaseConfigurator<T> : PocoBaseExportConfigurator<T>
            where T: PocoOne
        {
            public PocoOneExportBaseConfigurator(string sheetName, string dataTableName)
                : base(sheetName, dataTableName)
            {
                AddColumn(o => o.Values != null ? string.Join(",", o.Values.Select(e => e.ToString())) : null, "Joined Values");
                AddCollectionColumns(o => o.Values, 5, "value#{0}");
            }
        }

        public class PocoOneExportConfigurator : PocoOneExportBaseConfigurator<PocoOne>
        {
            public PocoOneExportConfigurator(string sheetName, string dataTableName)
                : base(sheetName, dataTableName)
            {
            }
        }

        public class PocoTwoExportConfigurator : PocoOneExportBaseConfigurator<PocoTwo>
        {
            public PocoTwoExportConfigurator(string sheetName)
                : base(sheetName, sheetName)
            {
                AddColumn(o => o.IntegerFromPocoTwo);
            }
        }
