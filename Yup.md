[Formik（というかYup）でemailがユニークかどうかとかpasswordが一致するかなどを検証する](https://qiita.com/zaburo/items/ffa9a5b0230bc6aa91d8)

[ReactでFormik + Yupを使う最低限（reactstrapを添えて）](https://qiita.com/zaburo/items/61f3aa4cfb950a64f45e)

[formik step by step (React Native)](https://qiita.com/zaburo/items/f7908237936881305faa)

# yup.string
- string.required
- string.length
- string.min
- string.max
- string.matches
- string.email
- string.url
- string.ensure
- string.trim
- string.lowercase
- string.uppercase

# yup.number
- number.min
- number.max
- number.lessThan
- number.moreThan
- number.positive
- number.negative
- number.integer
- number.truncate
- number.round

# yup.boolean

# yup.date
- date.min
- date.max

# yup.array
- array.of
- array.required
- array.min
- array.max
- array.ensure
- array.compact

# yup.object
- object.shape
- object.from
- object.noUnknown
- object.camelCase
- object.constantCase

# yup
- yup.reach
- yup.addMethod
- yup.ref
- yup.lazy
- ValidationError

# mixed
- .clone(): Schema
- .label(label: string): Schema
- .meta(metadata: object): Schema
- .describe(): SchemaDescription
- .concat(schema: Schema)
- .validate(value: any, options?: object): Promise<any, ValidationError>
- .validateSync(value: any, options?: object): any
- .validateAt(path: string, value: any, options?: object): Promise<any, ValidationError>
- .validateSyncAt(path: string, value: any, options?: object): any
- .isValid(value: any, options?: object): Promise<boolean>
- .isValidSync(value: any, options?: object): boolean
- .cast(value: any, options = {}): any
- .isType(value: any): boolean
- .strict(isStrict: boolean = false): Schema
- .strip(stripField: boolean = true): Schema
- .withMutation(builder: (current: Schema) => void): void
- .default(value: any): Schema
- .default(): Any
- .nullable(isNullable: boolean = true): Schema
- .required(message?: string | function): Schema
- .notRequired(): Schema
- .typeError(message: string): Schema
- .oneOf(arrayOfValues: Array<any>, message?: string | function): Schema - Alias: equals
- .notOneOf(arrayOfValues: Array<any>, message?: string | function)
- .when(keys: string | Array<string>, builder: object | (value, schema) => Schema): Schema
- .test(name: string, message: string | function, test: function): Schema
- .test(options: object): Schema
- .transform((currentValue: any, originalValue: any) => any): Schema