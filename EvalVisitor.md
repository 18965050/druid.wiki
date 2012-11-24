EvalVisitor是Druid SQL Parser中用于对SQL表达式求值的Visitor。

      public interface SQLEvalVisitor extends SQLASTVisitor {
            // 设置求值的参数
            void setParameters(List<Object> parameters);
      }

