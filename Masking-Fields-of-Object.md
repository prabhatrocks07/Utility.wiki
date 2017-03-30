public class MaskAnnotationImpl {
	public void mask(Object obj) throws DataEncapsulationException {
		Class className = obj.getClass();
		Field[] fields = className.getDeclaredFields();
		for (Field field : fields) {
			field.setAccessible(true);
			if (field.isAnnotationPresent(Mask.class)) {
				String fieldName = field.getName();
				String getMethodName = CommonUtil.getMethodName(fieldName, "get");
				String setMethodName = CommonUtil.getMethodName(fieldName, "set");
				try {
					Method getterMethod = obj.getClass().getMethod(getMethodName, null);
					int beginIndex = field.getAnnotation(Mask.class).beginIndex();
					int endIndex = field.getAnnotation(Mask.class).endIndex();
					String maskCharacter = field.getAnnotation(Mask.class).maskCharacter();
					Class<?> returnType = field.getType();
					Object fieldValue = getterMethod.invoke(obj);
					Object maskedData = getMaskedData(fieldValue.toString(), beginIndex, endIndex, maskCharacter);
					Method setterMethod = obj.getClass().getMethod(setMethodName, returnType);
					setterMethod.invoke(obj, maskedData);
				} catch (ReflectiveOperationException e) {
					throw new DataEncapsulationException(e.getMessage());
				}
			}
		}
	}


private Object getMaskedData(String fieldValue, int beginIndex,
			int endIndex, String maskCharacter) {
		int fieldValueLength = fieldValue.length();
		if (fieldValueLength >= beginIndex && fieldValueLength <= endIndex) {
			int length = endIndex - beginIndex;
			String subString = null;
			if (endIndex != 0) {
				subString = fieldValue.substring(beginIndex, endIndex);
			} else if (beginIndex != 0) {
				subString = fieldValue.substring(beginIndex);
			}
			if (subString == null) {
				length = fieldValueLength;
				subString = fieldValue;
			}
			String replaceValue = String.format("%0" + length + "d", 0).replace("0", maskCharacter);
			fieldValue = fieldValue.replace(subString, replaceValue);
		}
		return fieldValue;
	}